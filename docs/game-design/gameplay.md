# Gameplay

[Back to the GDD index](README.md)

Status — Draft

## Core Loop

See [Core Loop](core-loop.md) for the minute-by-minute, session, and long-term loops, including the intended player feelings at each step.

## Player Actions and Controls

### Input Methods

PC play supports keyboard and mouse, keyboard-only alternatives, and a game controller. All gameplay actions can be rebound for keyboard, mouse buttons, and controller, including movement directions. The bindings below are the defaults.

### Movement and Jumping

Horizontal movement reaches a consistent run speed quickly and stops promptly when input is released. The controller uses this same movement behavior.

Jump produces a fixed-height jump regardless of how long the button is held. The player can steer horizontally in the air. Run speed, jump height, and air steering strength will be tuned during prototyping.

### Ladders and Suspended Lines

- Press Up or Down when aligned with a ladder to attach and climb. Releasing the climbing input holds position. Jump detaches from the ladder.
- Continuing Down past the bottom of a ladder makes the player fall if there is no supporting tile below.
- Reachable suspended lines are grabbed automatically. Left or Right moves the player hand over hand along the line. Releasing horizontal input leaves the player dangling.
- Down or Jump releases a suspended line into a fall. After deliberate release, automatic re-grab is briefly suppressed so the player can clear the line.

### Melting Gun

Melt Left and Melt Right are separate actions. Each targets the adjacent floor tile one column to its specified side and one tile below the player's feet. The chosen side is independent of facing direction, allowing the player to melt ahead or behind without turning. Mouse position does not determine the target.

The gun can fire while the player is supported by solid ground or a trapped creature. Each press melts one valid target tile after a brief visual effect. Both actions share a short cooldown, and an invalid target produces clear feedback. Controller triggers fire once per press. Effect duration and cooldown duration will be tuned in the prototype.

If both melt actions are pressed simultaneously while the player is moving horizontally, attempt the shot in the movement direction. If the player is horizontally stationary, attempt the right shot. A single directional press always selects its specified side.

### Scanner

Scan is a dedicated action that can be activated while moving. A successful pulse reports remaining treasure locations and highlights creatures carrying concealed treasure when the ping reaches them. The carrier highlight is the only direct confirmation of a concealed treasure before it is dropped. Each pulse starts the scanner cooldown. Interference produces a clearly signaled failed reading with no carrier highlights and uses the same cooldown. Scan readiness is clearly indicated. See the [approved scanner rules](core-loop.md#scanner) for details.

### Automatic Interactions

Treasure collects automatically on contact, including treasure dropped above a trapped creature. Once all treasure is collected and the exit is revealed, crossing the exit boundary advances to the next level.

### Pause

Pause freezes player and creature movement, tile reformation, and action cooldowns until the player resumes.

### Default Bindings

| Action | Keyboard and mouse | Game controller |
| --- | --- | --- |
| Move or shimmy left/right | A/D or Left/Right arrows | Left stick horizontal or D-pad Left/Right |
| Attach to ladder and climb up/down | W/S or Up/Down arrows | Left stick vertical or D-pad Up/Down |
| Jump from the ground | Space | Bottom face button |
| Detach from ladder | Space | Bottom face button |
| Continue downward off an unsupported ladder bottom | S or Down arrow | Left stick Down or D-pad Down |
| Drop from suspended line | S, Down arrow, or Space | Left stick Down, D-pad Down, or bottom face button |
| Melt Left | Left mouse button or Q | Left trigger |
| Melt Right | Right mouse button or E | Right trigger |
| Scan | F | Top face button |
| Pause or resume | Esc | Menu/Options button |
| Grab a reachable suspended line | Automatic | Automatic |
| Collect treasure or cross a revealed exit | Automatic on contact | Automatic on contact |

Controller face buttons are identified by physical position. The bottom face button is A on an Xbox layout, Cross on a PlayStation layout, and B on a Nintendo layout. The top face button is Y on Xbox, Triangle on PlayStation, and X on Nintendo. These mappings describe controller layouts for the PC release.

### Prototype Tuning

- Run speed, jump height, and horizontal air steering strength.
- The brief re-grab suppression after dropping from a suspended line.
- Melting effect duration and the shared melt cooldown.
- Scanner cooldown, reading duration, and interference behavior, as specified in the [Core Loop tuning decisions](core-loop.md#deferred-decisions-and-tuning).

## Rules and Objectives

### Level Objective and Completion

Collect every treasure in the level, including treasure carried by creatures, to reveal the exit. The exit appears by completing a ladder or opening a wall. Treasure held by a creature remains uncollected until the player recovers it.

Levels have no time limit. Pursuing creatures and reforming tiles provide the pressure. After the last treasure is collected, creatures continue their normal pursuit. The player must cross the revealed exit alive to complete the level.

If a lethal event and exit crossing occur simultaneously, death takes priority. The attempt fails and the level is not completed.

### Death and Falling

Contact with an active creature kills the player. The safe top of a trapped creature supports traversal, while another active creature crossing that surface remains lethal.

For the player, landing after descending more than eight tile heights is fatal. Descending eight tile heights or less is safe. Measure the descent from the start of the fall, or from a jump's apex, to the landing surface. Successfully grabbing a ladder or suspended line arrests the fall and resets its distance. Landing on a trapped creature uses the same distance rule.

Creatures survive landing after a fall of any distance. If the descent exceeds the player's maximum safe fall distance, currently eight tile heights, the creature is stunned on landing. Falls of eight tile heights or less do not cause a fall stun. The initial stun duration is one second, to be tuned during prototyping and playtesting. The stun threshold follows the player's safe-fall threshold if that value changes.

Death costs one life and restores the current level to its initial state, including player and creature positions, treasure, tiles, and the unrevealed exit. Score returns to the value recorded on entering that level. Previously completed levels remain saved. With lives remaining, the automatic retry follows the [approved death and retry rules](core-loop.md#death-and-automatic-retry).

### Meltable Terrain and Reformation

The melting gun has unlimited use, governed by its shared shot cooldown and the targeting and support restrictions in [Melting Gun](#melting-gun). Only clearly marked meltable tiles can be removed. Permanent terrain remains solid and visually distinguishable.

A melted tile's reformation timer starts when melting completes. A creature falling into the hole does not restart the timer. Reformation timing must be communicated clearly, and its duration will be tuned during prototyping.

If the player occupies a tile's space when it reforms, the tile pushes the player onto its restored surface. Reformation itself is safe. Contact with an active creature remains lethal. Level geometry must provide clearance for this upward displacement above meltable tiles.

### Creatures, Traps, and Treasure Recovery

Each creature can carry at most one treasure. On pickup, the treasure disappears from view and remains concealed while carried. A successful scanner ping highlights the carrier when the pulse reaches it. Falling into a melted hole traps the creature until the tile reforms and releases it above the restored surface. One trapped creature fills the hole and provides a crossing surface for the player and other creatures. Creatures crossing the top remain active.

A trapped carrier immediately drops its treasure as a visible pickup onto the safe surface above its body. Crossing that surface collects the treasure. If the treasure remains there when the tile reforms and releases its carrier, that creature automatically reclaims it, concealing it again.

### Scoring

| Event | Base points | Award rule |
| --- | --- | --- |
| Collect a treasure | 100 | Award once when the player collects that treasure during the attempt. |
| Recover a treasure previously carried by a creature | +50 | Add once to that treasure's pickup value if any creature carried it at least once during the current attempt. |
| Complete a level | 500 | Award once when the living player crosses the revealed exit. |

Each award is multiplied by the run's selected difficulty multiplier. The initial multipliers are Easy ×0.5, Standard ×1, and Hard ×2, rewarding completion of the same objectives on harder difficulties. Apply the multiplier once when awarding points, including the treasure recovery bonus and level-completion award.

| Difficulty | Multiplier | Treasure | Recovery bonus | Level completion |
| --- | --- | --- | --- | --- |
| Easy | ×0.5 | 50 | +25 | 250 |
| Standard | ×1 | 100 | +50 | 500 |
| Hard | ×2 | 200 | +100 | 1,000 |

For example, collecting a treasure previously carried by a creature awards 75 points on Easy, 150 on Standard, or 300 on Hard. Difficulty remains fixed for the run, including after quitting and continuing, so its multiplier also remains fixed. Saved scores already include the multiplier and are restored directly when restarting or continuing a level.

Base values and multipliers are initial values for playtesting. Trapping creatures alone awards no points. Multiple instances of carrying or reclaiming the same treasure award its recovery bonus only once. Resetting the level clears each treasure's carried-history flag and discards points earned during the failed attempt. Completing a level retains its earned score as the player enters the next level.

### Runs, Progress, and Game Over

Each new run begins with zero score and the selected difficulty’s life allowance, five on Easy, three on Standard, or one on Hard. Runs award no extra lives. Remaining lives carry forward after completing a level.

At zero lives, the run ends and the Level Screen opens with Level 1 selected in the same difficulty. Players may select any completed level or the next unfinished level for their chosen difficulty to start a new run. Levels follow one continuous numbered sequence, including during replay runs.

Completed-level progress is saved when the player reaches the exit. Quitting preserves remaining lives, and continuing restarts the current level with its entry score. See [Save and Resume](core-loop.md#save-and-resume) for the full continuation rule.

### Completing the Game

Successfully exiting the final level awards its completion points, saves its completion, and shows a completion summary with the final run score. The player then returns to Level Select with all levels available in the completed difficulty. Starting another run begins with zero score and the chosen difficulty’s life allowance.

## Challenge and Progression

### Progression Through Mastery

All approved movement abilities, the melting gun, and the scanner are available from the first level. Their capabilities remain consistent throughout progression. Players advance by mastering the toolkit and completing increasingly demanding situations. Completing a level unlocks the next numbered level in the selected difficulty.

### Learning and Challenge Development

Early numbered levels teach the toolkit through short contextual prompts and readable layouts. Introduce a skill in a manageable situation before combining it with pursuit and other skills. All abilities remain available, and normal treasure, scoring, life, and failure rules apply for the chosen difficulty.

Difficulty rises in waves. Clearly introduce a challenge, develop it through combinations, and provide occasional easier levels before escalating again. Easier levels sustain pursuit while giving players room to apply familiar skills.

Later levels increase challenge through route complexity, riskier treasure placement, traversal combinations, and overlapping pursuers. Movement and timing remain consistent within each difficulty so players can apply what they have learned. Readable danger and usable escape opportunities take priority over increased pressure, following the [ranked Design Pillars](overview.md#design-pillars).

### Difficulty Modes

| Mode | Starting lives | Creature speed | Melted-hole lifetime | Score multiplier |
| --- | --- | --- | --- | --- |
| Easy | 5 | Slower than Standard | Longer than Standard | ×0.5 |
| Standard | 3 | Baseline | Baseline | ×1 |
| Hard | 1 | Faster than Standard | Shorter than Standard | ×2 |

Exact creature speeds and hole lifetimes will be established through playtesting. Each mode retains its timing values across the level sequence. All modes share the same toolkit, objectives, eight-tile safe-fall threshold, base scoring events, and rule that runs award no extra lives. Score awards use the mode's multiplier as defined in [Scoring](#scoring).

### Mode Selection and Saved Progress

Players select difficulty when starting a new run. A new run starts with zero score and that mode’s life allowance. Difficulty remains fixed for the run, including after quitting and continuing.

Each difficulty tracks its own completed-level unlocks. Level Select offers completed levels and the next unfinished level for the selected mode. Game over returns to Level 1 selected in that same mode. Completing the final level makes the full sequence available for replay within that difficulty.

### Practice and Repeated Failure

Players can retry the current challenge, practice completed levels, or start a new run in another difficulty using that mode’s unlocks. The selected mode’s authored challenge persists after repeated deaths. Early contextual teaching prompts support learning within the main level sequence.

Replay supports more confident escapes, better routes, and improved use of traps and treasure recovery. Each replay run follows the same completion, scoring, and life rules as other runs in its selected difficulty.

### Prototype Evaluation

Playtesting should check whether players understand failures, recognize escape opportunities, and apply learned skills to later combinations. Evaluate the introductory levels, challenge peaks, and easier intervals against the intended suspense and arcade pacing.

The initial release’s level count remains deferred until the prototype establishes level duration, difficulty progression, and production effort. Mode-specific creature speeds and hole lifetimes also remain tuning decisions.
