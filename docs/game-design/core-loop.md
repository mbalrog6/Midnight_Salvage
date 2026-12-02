# Core Loop

[Back to the GDD index](README.md)

Status — Draft for review

## The Core Experience

Read the danger, commit to a treasure, improvise an escape, and repeat until every relic is collected. Then reach the revealed exit and enter the next level. The desired emotional rhythm is anticipation, commitment, alarm, ingenuity, brief relief, and renewed urgency.

This loop follows the [Game Pitch](pitch.md) and the ranked [Design Pillars](overview.md#design-pillars). Readable danger takes priority when pressure would prevent the player from understanding or responding to a threat.

## Minute-by-Minute Loop

These steps repeat throughout each minute of play. Their duration depends on the level and the player's decisions. The sequence can change immediately when a creature blocks a route or picks up treasure.

| Step | What the player does | What changes | Intended player feeling |
| --- | --- | --- | --- |
| Read and choose | While moving, locate nearby treasure, approaching creatures, and a possible escape route. Trigger a scanner pulse when a treasure reading would help. | The player chooses a short-term destination using the current layout and threats. | Alert anticipation — “I can get that if I move now.” |
| Commit to the treasure | Run, jump, climb a ladder, or grab and shimmy along a suspended line toward the chosen relic. | The player enters a dangerous position as pursuers close in. | Temptation and tension — “Get it, then get out.” |
| React and reshape | Melt a tile ahead or behind to open a route or lure a creature into a hole. Drop through an opening or change traversal routes as needed. | A blocked or dangerous route becomes a temporary opportunity. | Alarm turning into agency — “I can still make a way through.” |
| Exploit the opening | Escape through the gap or safely walk across a trapped creature, which acts as a solid tile. If it carried treasure, collect its immediate drop from the safe surface above its trapped body. | The player gains distance or recovers a required relic. Each creature can carry one treasure at a time. | Cleverness and a burst of relief — “That bought me just enough time.” |
| Adapt as danger returns | Move on as the tile reforms and releases the trapped creature above it. Reassess the remaining treasure and approaching threats. | The temporary advantage ends and the next chase develops. The escaping creature automatically reclaims its dropped treasure if it remains on the crossing surface. | Renewed urgency — “Keep moving.” |
| Finish the level | Collect the final treasure, then navigate to the exit revealed by a completed ladder or opened wall. | The objective shifts from collecting to reaching the next level. | Heightened anticipation, then release — “Almost there… I made it.” |

Contact with a pursuing creature kills the player. Contact with the safe top of a trapped creature supports traversal. Danger and safe footing should be visually readable during fast movement.

When a death interrupts the loop, the intended emotional progression is a sharp setback, recognition of the mistake, and determination to try a better response. Death consumes one life and fully resets the level. With lives remaining, the player automatically retries after a brief death cue. At zero lives, the run ends and the Level Screen opens.

## Session Loop

A session consists of play across one or more levels and may include multiple runs. Each new run begins with zero score and the chosen difficulty’s life allowance, five on Easy, three on Standard, or one on Hard. A continuing run retains its selected difficulty and remaining lives and restarts its current level using that level’s entry score.

| Step | What the player does | Intended player feeling |
| --- | --- | --- |
| Enter or resume | Start a new run from any completed level or the next unfinished level in the selected difficulty, or continue a saved run from the beginning of its current level. Recognize the immediate objective and begin moving. | Anticipation and purpose — “Let's see how far I get.” |
| Attempt and adapt | Repeat the minute-by-minute loop, learning routes and adjusting when creatures disrupt them. | Absorption and escalating confidence — “I'm getting a feel for this.” |
| Learn from a death | Lose one life, identify the failed decision, and automatically retry after approximately one to two seconds if lives remain. The level and its score gains reset. | Brief frustration followed by resolve — “I know what to change.” |
| Clear a level | Collect every treasure and reach the revealed exit. Save completion, retain score and remaining lives, and advance to the next numbered level. | Relief and accomplishment — “I earned that escape.” |
| End a run | After the last life is lost, return to the Level Screen with Level 1 selected in the same difficulty. Choose a completed level or the next unfinished level in the chosen mode to begin a fresh run with that mode’s life allowance and zero score. | Disappointment followed by choice and resolve — “Start fresh, or tackle that level again?” |
| Continue or finish the session | Continue playing or quit. Quitting preserves remaining lives and completed levels. Returning restarts the current level with its entry score. | Satisfaction and anticipation — “I can come back and try again.” |

Session length emerges from the player’s available time and attempts. The save, reset, and run rules below define how progress carries between sessions.

## Long-Term Loop

Long-term progression follows one continuous numbered level sequence and mastery of the established movement and melting mechanics. Difficulty rises in waves, with clear introductions, combinations of familiar challenges, and occasional easier levels before further escalation.

| Step | What the player does | Intended player feeling |
| --- | --- | --- |
| Learn the tools | Build confidence with movement, tile melting, temporary traps, and treasure recovery in readable situations. | Discovery and growing competence — “I understand what I can do.” |
| Combine the tools | Apply those skills to new arrangements of treasure, traversal routes, and pursuing creatures across successive outposts. | Curiosity and challenge — “How do I use what I know here?” |
| Develop improvisation | Recognize threats earlier, recover from disrupted routes, and use trapped creatures as temporary footing. | Resourcefulness and mastery — “I can rescue a bad situation.” |
| Complete the journey | Clear the planned sequence of levels by collecting their treasure and reaching their exits. | Achievement and closure — “I made it through.” |
| Return for mastery | Choose a completed level on the Level Screen to start a new run and practice cleaner routes and more confident escapes. Completing it advances to the next numbered level. | Ownership and renewed challenge — “I can handle that better now.” |

## Approved Rules

### Save and Resume

Progress saves automatically when the player collects every treasure and reaches the exit. Completed levels remain unlocked within their difficulty, and advancing beyond the furthest cleared level in that difficulty unlocks the next numbered level. Each difficulty tracks its own unlocks, and a continuing run retains its selected difficulty.

Quitting during a level preserves the run’s remaining lives. Continuing restarts that level from its initial state and restores the score recorded when the level was entered. Points earned during the unfinished level are discarded, while lives already lost remain spent.

### Death and Automatic Retry

Each death costs one life and fully resets the current level. The player returns to the starting position, all treasure returns to its original placement, creatures return to their starting states with no carried treasure, melted tiles are restored, and the exit returns to its initial locked or hidden state. Previously completed levels remain saved.

The score returns to its value when the player entered the level. Points from the failed attempt are discarded. Completing a level retains the earned score as the player enters the next level.

If lives remain, show a clear death cue and updated life count, then automatically restart after approximately one to two seconds. This timing is an initial playtest target.

### Lives, Game Over, and Level Selection

A new run starts with zero score and five lives on Easy, three on Standard, or one on Hard. Remaining lives carry forward after completing a level. At zero lives, the run ends and the Level Screen opens with Level 1 selected in the same difficulty. Players may select any completed level or the next unfinished level for their chosen difficulty to begin a new run with that mode’s life allowance and zero score. Difficulty remains fixed for the run.

Levels form one continuous numbered sequence. During a run, completing a level advances to the following numbered level, including when the run began on an earlier completed level.

### Difficulty Progression

Difficulty rises in waves. Introduce a new challenge in a readable situation, develop it through combinations of routes, creatures, and treasure placement, then provide occasional easier levels before escalating again. Easier levels still sustain pursuit while giving players room to apply what they have learned. Readability and usable escape opportunities take priority over added pressure. See [Challenge and Progression](gameplay.md#challenge-and-progression) for learning, difficulty modes, and mode-specific unlocks.

### Scanner

The scanner helps locate remaining treasure, including treasure currently carried by a creature. The player activates a pulse with a dedicated input while continuing to move. Each pulse starts a short cooldown, and scan readiness is clearly indicated.

A successful pulse reports treasure locations at the time of scanning. Carried treasure is concealed, and a successful ping highlights its carrier when the pulse reaches the creature. This highlight provides the player's only direct confirmation of a concealed treasure before it is dropped. Interference can cause a pulse to fail, producing an unmistakable failure cue and no treasure locations or carrier highlights while using the normal cooldown. The display distinguishes a successful reading from interference. The player must still reach and collect every treasure to reveal the exit.

### Dropped Treasure

When a creature carrying treasure falls into a melted hole, it immediately drops that treasure onto the safe surface above its trapped body. The player collects it by crossing the surface. If the treasure remains there when the tile reforms and releases the creature, that creature automatically reclaims it. Each creature carries at most one treasure.

## Deferred Decisions and Tuning

- Decide the initial release’s level count after a representative prototype establishes level duration, difficulty progression, and the effort needed to build and test levels.
- Tune the automatic retry delay, with approximately one to two seconds as the approved initial target.
- Tune scanner cooldown, display duration, and interference frequency and causes during prototyping.
- Scoring awards are defined in [Gameplay](gameplay.md#scoring), with initial values to balance through playtesting. Run-start and level-reset score behavior are established above.

Further implementation details can be developed in [Gameplay](gameplay.md) and [Levels and Content](levels-and-content.md).
