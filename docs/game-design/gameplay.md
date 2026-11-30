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

Scan is a dedicated action that can be activated while moving. A pulse reports remaining treasure locations, including treasure carried by creatures, and starts the scanner cooldown. Interference produces a clearly signaled failed reading and uses the same cooldown. Scan readiness is clearly indicated. See the [approved scanner rules](core-loop.md#scanner) for details.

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

Landing after descending more than eight tile heights is fatal. Descending eight tile heights or less is safe. Measure the descent from the start of the fall, or from a jump's apex, to the landing surface. Successfully grabbing a ladder or suspended line arrests the fall and resets its distance. Landing on a trapped creature uses the same distance rule.

Death costs one life and restores the current level to its initial state, including player and creature positions, treasure, tiles, and the unrevealed exit. Score returns to the value recorded on entering that level. Previously completed levels remain saved. With lives remaining, the automatic retry follows the [approved death and retry rules](core-loop.md#death-and-automatic-retry).

### Meltable Terrain and Reformation

The melting gun has unlimited use, governed by its shared shot cooldown and the targeting and support restrictions in [Melting Gun](#melting-gun). Only clearly marked meltable tiles can be removed. Permanent terrain remains solid and visually distinguishable.

A melted tile's reformation timer starts when melting completes. A creature falling into the hole does not restart the timer. Reformation timing must be communicated clearly, and its duration will be tuned during prototyping.

If the player occupies a tile's space when it reforms, the tile pushes the player onto its restored surface. Reformation itself is safe. Contact with an active creature remains lethal. Level geometry must provide clearance for this upward displacement above meltable tiles.

### Creatures, Traps, and Treasure Recovery

Each creature can carry at most one treasure. Falling into a melted hole traps the creature until the tile reforms and releases it above the restored surface. One trapped creature fills the hole and provides a crossing surface for the player and other creatures. Creatures crossing the top remain active.

A trapped carrier immediately drops its treasure onto the safe surface above its body. Crossing that surface collects the treasure. If the treasure remains there when the tile reforms and releases its carrier, that creature automatically reclaims it.

### Scoring

| Event | Points | Award rule |
| --- | --- | --- |
| Collect a treasure | 100 | Award once when the player collects that treasure during the attempt. |
| Recover a treasure previously carried by a creature | +50 | Add once to that treasure's pickup value if any creature carried it at least once during the current attempt. |
| Complete a level | 500 | Award once when the living player crosses the revealed exit. |

These are initial values for playtesting. Trapping creatures alone awards no points. Multiple instances of carrying or reclaiming the same treasure do not multiply its recovery bonus. Resetting the level clears each treasure's carried-history flag and discards points earned during the failed attempt. Completing a level retains its earned score as the player enters the next level.

### Runs, Progress, and Game Over

Each new run begins with three lives and zero score. Runs award no extra lives. Remaining lives carry forward after completing a level.

At zero lives, the run ends and the Level Screen opens with Level 1 selected. Players may select any completed level or the next unfinished level to start a new run. Levels follow one continuous numbered sequence, including during replay runs.

Completed-level progress is saved when the player reaches the exit. Quitting preserves remaining lives, and continuing restarts the current level with its entry score. See [Save and Resume](core-loop.md#save-and-resume) for the full continuation rule.

### Completing the Game

Successfully exiting the final level awards its completion points, saves its completion, and shows a completion summary with the final run score. The player then returns to Level Select with all levels available. Starting another run begins with three lives and zero score.

## Challenge and Progression

TBD.
