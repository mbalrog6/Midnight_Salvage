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

TBD.

## Challenge and Progression

TBD.
