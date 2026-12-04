# The trigger system: how level rules work

A level's rules are **triggers**: "when this happens, if these hold, do these". They run inside
the game (`src/game/Trigger.c`, `src/game/Action.c`); their binary form comes from the retail
packs; their text form is what the level editor writes. This page is the reference for both:
what every type and action means, how the parameters are laid out, and how to write triggers
for a new Challenge, Mission, Battle round or Joyride.

The level editor's user guide (`docs/level-editor.md`, §3) explains the trigger screen;
`docs/xdl-format/README.md` §10.6 explains the files. This page is the *what the game does*
half. When they disagree, the code wins: `src/game/include/Trigger.h` defines every number,
`src/game/data_gen.c` the per-type limits, and the generated `HWVX-SDL/schemas/Trigger.schema.json`
is the machine-readable copy the tools all read.

## Contents

1. What a trigger is
2. How triggers run
3. Trigger types
4. Conditions
5. Actions
6. Parameters: the kinds
7. Keywords (tokens) and operators
8. Operands and code variables
9. Switches and tables
10. Links: naming game objects
11. Limits
12. Recipes: the usual level shapes
13. Where the definitions live

---

## 1. What a trigger is

One trigger record (`struct Trigger`, `Trigger.h`, 0x2C bytes):

| field | offset | what it is |
|---|---|---|
| `type` | 0x00 | what it waits for (`TRIGGER_*`, 0-27); in JSON its name, `airbox_entered` |
| `param` | 0x04 | the type's parameters: a small block of words behind a pointer, laid out by the type (section 3) |
| `paramWords` | 0x08 | the block's word count (written by the packer; the game never reads it) |
| `conditions` | 0x0C | an array of `numConditions` more Trigger records, used only as conditions |
| `numConditions` | 0x10 | how many |
| `actions` | 0x14 | an array of `numActions` TriggerAction records (section 5) |
| `elseActions` | 0x18 | a second action list, used only by `player_vehicle_in_air` (run when the car lands) |
| `numActions` | 0x1C | how many actions |
| `numElseActions` | 0x20 | how many else-actions |
| `state` | 0x24 | `armed` / `fired` / `done` bits: run-time only, 0 in every pack file |
| `mode` | 0x28 | how the conditions combine: `all` (0), `any` (1), `not_all` (2), `none` (3) |

A trigger file (`triggers/NAME.jsonc`) is the same record in text: named types and actions, links
written as `level://volumes/cp1` instead of pointers, and the parameter blocks written out as
JSON objects (section 6). The level compiler turns it back into words and pointers
(`xdlrs::tac`, mirroring `xdl_tac.py`); the schema validates both.

A trigger has a **name** in the project only (`level://triggers/NAME`): it is how other triggers
and checks refer to it while editing. In the compiled pack it is `trigger/N` by table order.

## 2. How triggers run

The game keeps every level's triggers in one table and walks it every frame
(`Trigger_HeartBeat`), except the types marked *event* in section 3: those wait on the game's
event lists (a pickup happened, an interface closed) and are checked only when the event fires.

Each trigger moves through states (`state` bits):

* **armed** (1): waiting. Its conditions are checked (`TriggerCheckConditions`) whenever the
  event happens or, for polled types, every frame.
* **fired** (16): its `actions` ran; the actions' own `count` decides whether the trigger can
  fire again (a `count` of 1 means once; 4294967295, written `always`, means every time).
* **done** (2): finished; it never arms again.

`mode` says how the conditions combine: `all` (every condition must hold), `any` (one is
enough), `not_all` (at least one fails), `none` (no condition may hold). With no conditions at
all, `all` and `none` pass and `any` and `not_all` fail.

Actions run in list order through the game's action queue (section 11); `delayInit` waits that
many milliseconds before the first run, `delay` between runs.

`pause_tac_system` freezes the whole system (every trigger), which is what the retail pause
menus do.

## 3. Trigger types

`TRIGGER_*` (`Trigger.h`). **Params** is the parameter block's layout, per kind
(section 6 explains each kind; `name[]Type` is a link list, `name:operand` a value or variable,
`name?Enum` a choice, `words` leaves the block raw). **Max** is how many of that type the game
allows live at once, counting the level's own plus the base ones kept
(`TriggerStats`, `data_gen.c`); going over is a check error in the editor. **Event** types run
only when the game posts the event.

| # | type | params | max | how it runs |
|---|---|---|---|---|
| 0 | `true` | *(none)* | 0 | always true; a constant (max 0: the game makes none) |
| 1 | `airbox_entered` | `volumes[]WorldVolume`, `cars[]TileCar` | 40 | polled: a car is inside any of the volumes |
| 2 | `airbox_exited` | `volumes[]WorldVolume`, `cars[]TileCar` | 20 | polled: a car is outside all of them |
| 3 | `airbox_stop_in` | `volumes[]WorldVolume`, `cars[]TileCar` | 10 | polled: a car is inside and nearly stopped |
| 4 | `destructible_killed` | `instances[]QuadInstance`, `how:u32` | 20 | event: one of the instances was destroyed |
| 5 | `creature_killed` | `words` | 20 | event: a creature was killed (raw: no named layout) |
| 6 | `item_pickup` | `items[]QuadItem`, `cars[]TileCar` | 10 | event: a car took one of the items |
| 7 | `interface_end` | `interface:link` | 40 | event: that interface screen was closed |
| 8 | `level_start` | *(none)* | 10 | polled: fires once when the level loads |
| 9 | `timer_value_check` | `timers[]WorldTimerSlot`, `value:operand`, `op:token` | 10 | polled: a timer compares against `value` (`less`/`greater`/`equal`...) |
| 10 | `moveable_end` | `words` | 10 | polled: a moveable reached its end (raw) |
| 11 | `variable_value_check` | `variables[]WorldVariableSlot`, `value:operand`, `op:token` | 60 | polled: a level variable compares against `value` |
| 12 | `vehicle_killed` | `cars[]TileCar` | 10 | event: one of the cars was destroyed |
| 13 | `p2p_activated` | `words` | 10 | polled: a point-to-point checkpoint passed (raw) |
| 14 | `creature_dropped_off` | `creatures[]TileCreature`, `cars[]TileCar` | 10 | event: a car dropped a creature off |
| 15 | `interface_pack_end` | `script:u32`, `pack:string` | 5 | polled: that interface pack finished |
| 16 | `vehicle_damage` | `cars[]TileCar`, `test:token`, `amount:s32`, `saved~cars` | 10 | polled: a car's damage vs `amount` (`damage_lost`, `damage_below`) |
| 17 | `player_vehicle_gear` | `unused:u32`, `gear:u32` | 10 | polled: the player's car is in that gear |
| 18 | `player_vehicle_in_air` | `unused:u32`, `time:s32`, `inAir:u32` | 10 | polled: the player's car has been airborne for `time` ms (`inAir` 1 up, 0 landed; its `elseActions` run on landing) |
| 19 | `item_volume_entered` | `volumes[]WorldVolume`, `items[]QuadItem` | 5 | polled: one of the items is inside the volume |
| 20 | `code_variable_value_check` | `op:token`, `var:codevar`, `value:operand` | 10 | polled: one of the game's built-in counters compares against `value` (section 8) |
| 21 | `creature_picked_up` | `words` | 10 | event: a car picked a creature up (raw) |
| 22 | `game_rounds_complete` | *(none)* | 5 | event: all the game's rounds are done |
| 23 | `game_round_x_complete` | *(none)* | 5 | event: one round is done |
| 24 | `item_dropped` | `items[]QuadItem`, `cars[]TileCar` | 5 | event: a car dropped one of the items |
| 25 | `movable_volume_entered` | `volumes[]WorldVolume`, `paths[]TilePath` | 10 | polled: a moveable on that path is in the volume |
| 26 | `sound_seq_queue_end` | *(none)* | 10 | event: the queued sound sequence finished |
| 27 | `creature_volume_entered` | `volumes[]WorldVolume`, `creatures[]TileCreature` | 40 | polled: a creature is inside the volume |

Types with `words` have no named layout yet: the tools keep their parameter block as raw words,
and the level editor shows them unchanged. Everything else round-trips to named fields.

Conditions use the same record (section 4), so a condition may be any of these types.

## 4. Conditions

A condition is a Trigger record used as a test: only its `type`, `param` and (rarely) `mode`
are read; its action lists are empty. `TriggerCheckConditions` combines them by the parent's
`mode`. Condition records live in their own array: 0x2C bytes each, pointed to from the
parent's `conditions`.

The usual conditions are `variable_value_check` (a counter reached a value) and
`timer_value_check` (the clock ran out). The samples chain checkpoints this way: `cp2` has a
condition "the `progress` variable equals 1", so it only counts after `cp1` raised it to 1.

## 5. Actions

`TRIGGER_ACTION_*` (`Action.h`/`Action.c`). Each `struct TriggerAction` (0x18 bytes): `type`,
`data` (the parameter block, laid out by the action's kind), `paramWords`, `delayInit`,
`count`, `delay`. In JSON the names appear instead of numbers, `data` as an object, and
`count: "always"` for 4294967295.

| # | action | data | what it does |
|---|---|---|---|
| 0 | `airbox_change_mode` | `mode:token`, `volumes[]WorldVolume` | turn a checkpoint volume on/off |
| 1 | `camera_set_targets` | `player:u32`, `camera?(TacCameraMode)`, `end:u32` | move the camera: `orbit`/`look_at`/`zoom`/`player` (section 9); `end` 31 hands control back |
| 2 | `destructible_change_mode` | `mode:token`, `instances[]QuadInstance` | revive/kill destructibles |
| 3 | `fx_point_change_mode` | `mode:token`, `points[]QuadFxPoint` | turn effect points on/off |
| 4 | `interface_play` | `interface:link` | show an interface screen (briefing, win, lose) |
| 5 | `item_change_mode` | `mode:token`, `items[]QuadItem` | spawn/remove pickups |
| 6 | `end_level` | `result:s32`, `arg:s32` | finish the level: result 4 (arg 0) **wins**; any other result loses (Challenge, Mission, Joyride) |
| 7 | `timer_change_value` | `op:token`, `timers[]WorldTimerSlot`, `value:operand` | `add`/`subtract`/`set` a clock (`set 60000` gives a minute) |
| 8 | `timer_change_mode` | `show:token`, `run:token`, `timers[]WorldTimerSlot` | show/hide the clock, run/pause it |
| 9 | `moveable_change_mode` | `speedMode:token`, `posMode:token`, `speed:u32`, `unused:u32`, `paths[]TilePath` | start/stop a moveable, set its speed or position |
| 10 | `music_change` | `vol`, `volTime`, `pitch`, `pitchTime`, `tempo`, `tempoTime` (f32), `orderMode:token`, `order:u32`, `orderType:token`, `tracks<MUSIC_TRACK>` | fade/pitch the music, set the track list (section 9) |
| 11 | `music_set_song` | `words` | start a song (raw) |
| 12 | `nav_point_change_mode` | `enabled:u32`, `points[]NavPoint` | show/hide navigation points |
| 13 | `pause_game` | `mode:token` | pause (`on`) / resume (`off`) |
| 14 | `speaker_change_mode` | `words` | turn a world speaker on/off (raw) |
| 15 | `target_arrow_set_target` | `type:u32`, `target:link` | aim the HUD's arrow at an object |
| 16 | `variable_change_value` | `op:token`, `variables[]WorldVariableSlot`, `value:operand` | `add`/`subtract`/`set`/`multiply`/`divide` a level counter (the workhorse: `progress` +1) |
| 17 | `vehicle_change_mode` | `mode:token`, `cars[]TileCar` | the car's mode: 0 spawn, 1 start driving, 3 stop, 9 respawn, 10 remove (the token names cover the common ones) |
| 18 | `vehicle_ai_set_named_path` | `words` | give an AI car a named path (raw) |
| 19 | `vertex_color_seq_change_mode` | `mode:token`, `sequences[]void` | start/stop colour sequences |
| 20 | `print_debug_string` | `what:u32`, `countdown:u32`, `value:any` | the on-screen message line: `what` 0 goal, 1 time, 2 laps, 3 score, 4 message, 5 stunt, 6 boost, 8 final; `countdown` 60 how long it stays; `value` the text link |
| 21 | `vehicle_teleport` | `unused:u32`, `teleporter:link`, `cars[]TileCar` | send cars through a teleporter |
| 22 | `vehicle_change_control` | `mode:token`, `unused:u32`, `cars[]TileCar` | take or give control (`lock_control`, `unlock_control`) |
| 23 | `set_player_vehicle` | `words` | put the player in another car (raw) |
| 24 | `vehicle_remove_item` | `what:u32`, `cars[]TileCar` | take an item away from a car |
| 25 | `vehicle_remove_creature` | `words` | take a creature away (raw) |
| 26 | `variable_change_mode` | `mode:token`, `variables[]WorldVariableSlot` | enable/disable a variable |
| 27 | `load_interface_pack` | `script:u32`, `pack:string` | load an interface pack |
| 28 | `play_interface_pack` | `script:u32`, `pack:string` | play it |
| 29 | `unload_interface_pack` | `script:u32`, `pack:string` | unload it |
| 30 | `end_interface_pack` | `script:u32`, `pack:string` | end it |
| 31 | `end_interface` | `all:s32`, `interface:link`, `later:any` | close an interface screen |
| 32 | `hud_change_mode` | `unused:u32`, `on:u32` | show/hide the whole HUD |
| 33 | `script_light_change_mode` | `words` | turn a scripted light on/off (raw) |
| 34 | `code_variable_modify_value` | `op:token`, `var:codevar`, `value:operand` | change a built-in counter (section 8); `var` 100 with a `cars` list unlocks cars |
| 35 | `mission_obj_change_mode` | `mode:token`, `objectives[]WorldObjective` | show/complete/enable a Mission objective |
| 36 | `pause_tac_system` | `mode:token` | freeze/unfreeze every trigger |
| 37 | `swap_ai_script` | `easy:any`, `medium:any`, `hard:any`, `expert:any`, `cars[]TileCar` | change an AI car's script by difficulty |
| 38 | `reset_game_round` | `resetMotion:u32`, `resetPosition:u32`, `jettison:u32` | reset the round |
| 39 | `round_complete` | `player:u32` | end the round for that player (Battle, Drag Race) |
| 40 | `vehicle_give_item` | `what:u32`, `item:any`, `cars[]TileCar` | hand an item to a car |
| 41 | `set_player_order` | `first:link`, `second:link`, `third:link`, `fourth:link` | set the finishing order |
| 42 | `play_sound_sequence` | `play:u32`, `queued:u32`, `sequence:any` | play a sound sequence |
| 43 | `creature_change_mode` | `mode:token`, `creatures[]TileCreature` | spawn/remove a creature |

## 6. Parameters: the kinds

A parameter block is a flat list of 4-byte words in a fixed order; the schema's `x-variants`
give each kind's order (generated from the `TAC_PARAMS_TRIGGER_*` and `TAC_PARAMS_ACTION_*`
macros in `Trigger.h`). The JSON spelling of each item kind:

| kind | in JSON | in words |
|---|---|---|
| `u32`, `s32` | a number | one word |
| `f32` | a number | one word of float bits |
| `vec3` | `[x, y, z]` | three float words |
| `token` | the keyword name | one word (section 7) |
| `link` | `"base://..."` / `"level://..."` / null | one pointer word |
| `any` | a link **or** a number | one word: a pointer where the pack has a relocation, else a number |
| `list` | `["level://...", ...]` | a count word, then that many pointer words |
| `scratch` | *(not written)* | reuses the words of another field (e.g. `vehicle_damage`'s `saved` mirrors `cars`) |
| `operand` | `{"const": 5}` / `{"variable": "level://variables/x"}` / `{"code": 1, "arg": 0}` | type word + value words (section 8) |
| `codevar` | `{"var": 20}` or `{"var": 100, "cars": [...]}` | var word, then a cars list (var < 100) or an arg word (var >= 100) |
| `switch` | `{"kind": "orbit", ...}` | a case word, then that case's items (section 9) |
| `table` | a list of records | a count word, then count copies of the record's fields |
| `string` | `"briefing"` | ASCII bytes, zero-terminated, padded to a word with zeros |
| `words` | `[w0, w1, ...]` | the raw block, each word a link or a number: kept for kinds with no named layout yet |
| `tail` | *(implicit)* | zero padding at the end of the block; the tools keep it as-is |

The block's order matters exactly; the schema's `x-variants` are the order. Changing a trigger's
type in the editor swaps in that type's whole block (`default_params`), because every type reads
different words.

## 7. Keywords (tokens) and operators

`TacToken` (`Trigger.h`) words are small integers; the schema's `x-tokens` maps each to a name.
The same words serve "switch a thing on/off" and "how to change a value":

* on/off style: `off` 0, `on` 1, `toggle` 2, `show` 23, `hide` 24, `remove` 25, `kill` 3,
  `kill_hidden` 26, `spawn` 10, `start` 11, `stop` 12, `pause` 7, `resume` 8, `to_start` 13,
  `to_end` 14, `ai_hold` 9, `set_speed` 6, `lock_control` 34, `unlock_control` 35,
  `order_loop` 39, `order_jump` 41.
* value operators (`op`) for `variable_change_value`, `timer_change_value`,
  `code_variable_modify_value`: `add` 15, `subtract` 16, `set` 17, `multiply` 45, `divide` 46.
* comparison operators (`op`) for `*_value_check`: `less` 20, `greater` 21, `equal` 22,
  `greater_equal` 47, `less_equal` 48.
* `vehicle_damage`'s `test`: `damage_lost` 42, `damage_below` 43.

## 8. Operands and code variables

An `operand` is the value a check or change works with:

```json
{ "const": 3 }                          // a literal number (float bits in the pack)
{ "variable": "level://variables/progress" }   // another record's current value
{ "code": 20, "arg": 0 }                // one of the game's built-in counters
```

A `codevar` says *which* built-in counter (`var`):

| var | counter |
|---|---|
| 1 | the car's health |
| 2 | the stunt counter |
| 3 | the turbo/boost meter |
| 20-27 | per-player lap/score counters |
| < 100 | the counter reads a `cars` list (whose car) |
| >= 100 | the counter reads one `arg` word instead (100: the car-unlock list used by `code_variable_modify_value` to unlock cars) |

## 9. Switches and tables

A `switch` item picks one of several shapes with a leading case word; the schema's `x-cases`
lists each case's items and the editor shows it as a **kind** dropdown.

`camera_set_targets`'s `camera` (`TacCameraMode`):

| kind | words |
|---|---|
| `look_at` | `fov`, `from:(TacPlace)`, `at:(TacPlace)` |
| `orbit` | `fov`, `radius`, `height`, `speed`, `around:(TacPlace)`, `at:(TacPlace)` |
| `zoom` | `from:(TacPlace)`, `at:(TacPlace)` |
| `player` | `from:(TacPlace)`, `at:(TacPlace)` |

A `TacPlace` (`x-cases`) is `car` 1 / `instance` 2 / `point` 3 / `path` 4 / `point4` 6 with a
`link` plus a `vec3 offset`, or `camera` 5 alone.

A `table` is a repeated fixed record. Only `MUSIC_TRACK` exists (`x-records`): `unused0`,
`track`, `active`, `vol` (f32), then six unused words, per row of `music_change`'s `tracks`.

## 10. Links: naming game objects

Parameter lists point at the world's records; in text those pointers are links
(`docs/xdl-format/README.md` §10.2):

* `base://ARCHIVE/world_0/World/0/tileCars/0` — a record in the player's own game data (the
  level never copies it).
* `level://volumes/cp1` — one of the level's own records, named in `level.jsonc`.
* `uid://name` — a record that travels with the level.

The data browser shows the same pointers as node ids (`trigger/3/param`) because a loaded pack
knows offsets, not project names.

## 11. Limits

* **Per type** (`TriggerStats`, section 3's **max** column): the game keeps only that many
  active triggers of a type at once, counting the level's own plus the base ones kept
  (`baseTriggers: all`). Over the limit is an editor check error; drop base triggers you don't
  need (the level-editor guide §3).
* **Action queue**: fired actions run through an 80-entry queue (`Action.c`); an action list
  longer than that (across everything firing at one moment) drops the overflow.
* **Records**: a condition is 0x2C bytes, an action 0x18; counts above 0x1000 are treated as a
  broken block by the tools.
* Strings are ASCII, padded to a whole word.

## 12. Recipes: the usual level shapes

The finished samples in `HWVX-SDL/tools/level-samples/` are the worked examples; these are the
patterns they use, in plain words.

**A checkpoint run** (`checkpoint-run`, Challenge): a `level_start` trigger plays the intro
(briefing screen, camera orbit, HUD off then on); one `airbox_entered` trigger per
`level://volumes/cpN`, each gated by a condition "the `progress` variable equals N-1", each
doing `variable_change_value add 1`; the last one's actions include `end_level result 4`
(won). A `timer_value_check` with `less` or `less_equal` 0 on the world's timer does
`end_level result 0` (lost).

**Two gates, then win** (`two-gates`): the same `progress` counter with two volumes, showing
that the order is just a chain of conditions.

**Collect a thing N times** (`gear-grab`): `item_pickup` events add to a counter; a
`variable_value_check` for "counter equals N" ends the level won.

**Beat the clock** (`short-sprint`): keep the base timer triggers (`baseTriggers: all`,
patch the timer's time), one airbox, `end_level 4`.

**A Mission**: objectives are the world's `WorldObjective` records; `print_debug_string`
(`what` 4) shows the next text; each stage's trigger does `mission_obj_change_mode` and sets
a `done` variable; the final one does `end_level 4`.

**A Battle / Drag round**: `round_complete player 0` ends the round for the player;
`reset_game_round` and `game_rounds_complete` drive the multi-round flow; there is no
`end_level` win result in these modes.

**Unlock a car**: `code_variable_modify_value` with `var` 100 and a `codevar` `cars` list.

**A cutscene intro**: `level_start` → `camera_set_targets kind orbit` around the player's car
for a few seconds, then a second `camera_set_targets kind player` (with `delayInit 3500`) to
hand the camera back, `hud_change_mode` and `interface_play` for the briefing screen.

## 13. Where the definitions live

| what | where |
|---|---|
| every number (`TRIGGER_*`, `TRIGGER_ACTION_*`, `TacToken`, states, modes) | `HWVX-SDL/src/game/include/Trigger.h` |
| how triggers actually run, per-type tests, `TriggerStats` dump | `HWVX-SDL/src/game/Trigger.c`, `src/game/data_gen.c` |
| each action's effect, the 80-slot queue | `HWVX-SDL/src/game/Action.c` |
| the machine-readable format (all tables above are generated from it) | `HWVX-SDL/schemas/Trigger.schema.json` (`x-variants`, `x-tokens`, `x-operands`, `x-cases`, `x-records`) |
| text ↔ bytes codec (both implementations stay byte-exact mirrors) | `HWVX-SDL/tools/xdl_tac.py` (reference), `tools/xdlrs/src/tac.rs` (the editor and compiler) |
| the files themselves | `docs/xdl-format/README.md` §10; a level's `triggers/NAME.jsonc` |
| worked examples | `HWVX-SDL/tools/level-samples/*/triggers/` |
| the editor's trigger screen | `docs/level-editor.md` §3 |
