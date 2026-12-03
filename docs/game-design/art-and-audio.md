# Art and Audio

[Back to the GDD index](README.md)

Status — Draft for review

## Visual Direction

### Clean Illustrated Chibi Anime

Use clean illustrated 2D artwork based on the established [Finn Mercer](finn-mercer.md) and [Juno Vale](juno-vale.md) character designs. Preserve their expressive faces, distinctive hair, youthful adult identities, readable silhouettes, crisp outlines, and controlled cel shading. Simplify small costume details at gameplay size while retaining the shapes that identify each character.

Finn's brown expedition clothing, backpack, melting gun, and scanner establish practical frontier adventure. Juno's pink-and-purple hair, frilly clothing, and cyan accessories add eccentricity and warmth. Use their references to guide the wider cast, props, and environments. The green reference-sheet backgrounds are preparation backgrounds only.

The tone is lighthearted science-fiction adventure with suspense from pursuit and narrow escapes. The [ranked Design Pillars](overview.md#design-pillars) govern presentation: readable danger takes priority over decorative detail, dramatic lighting, and effects.

### Characters and Wildlife

The opening pursuer uses a **scrappy alien predator** direction: a distinct, sharper silhouette, threatening movement, and stylized anime expressions. It should look dangerous in pursuit while still belonging to the same illustrated world as Finn and Juno. Trapped reactions can provide comic relief without obscuring when a creature becomes active again.

Start with the single pursuer type established in [Levels and Content](levels-and-content.md#opening-wildlife). Its exact species, anatomy, and colors remain to be designed. Its body must support readable running, ladder climbing, suspended-line traversal, falling, and trapping poses.

Carried treasure remains concealed. Do not add a persistent bulge, glow, special expression, carrying animation, or sound loop that identifies a carrier. The successful scanner highlight remains the only direct confirmation of concealed treasure before its drop, following [Gameplay](gameplay.md#creatures-traps-and-treasure-recovery).

### Environments and World Palettes

Use illustrated outposts with simplified structural shapes, clear walkable edges, and restrained surface detail. Foreground gameplay objects should separate clearly from quieter backgrounds through value, outline, shape, and color. Background machinery, scenery, and props must not resemble usable platforms, ladders, suspended lines, or pickups.

| World | Palette and material direction | Storytelling details |
| --- | --- | --- |
| Dusty frontier | Warm sand, rust, weathered metal, and restrained cool technology accents. Keep Finn's brown silhouette distinct from the scenery. | Cargo labels, repair patches, abandoned loading equipment, and wildlife nests. |
| Tropical frontier | Layered greens and weathered structures, with subdued background foliage and clear route edges. | Roots around storage areas, faded signs, and human spaces reclaimed by wildlife. |
| Icy frontier | Cool blue-gray structures and pale frost, with controlled warm utility lights. Preserve contrast around icy platforms and bright pickups. | Insulated cargo, frosted equipment, and improvised maintenance. |
| Alien repository | A distinct palette developed around recurring relic motifs; final colors remain TBD. | Repeated symbols, shapes, and artifact arrangements connecting earlier discoveries. |

Environments and props communicate most of the story, following [World and Story](world-and-story.md#tone-and-environmental-storytelling). Decorative detail should reward observation while keeping routes and threats immediately legible.

### Gameplay Readability and Effects

| Element | Visual requirement |
| --- | --- |
| Meltable and permanent terrain | Distinct construction, surface markings, and edge treatment; do not rely on color alone. |
| Melting | A brief directional effect clearly connects Finn's action to the targeted tile without hiding nearby threats. |
| Tile reformation | A consistent visual progression communicates the approaching return of the tile. Scale it to the actual remaining lifetime on each difficulty. |
| Trapped creatures | Show the safe top surface and trapped state clearly. Active creatures crossing above remain visually distinct threats. |
| Fall-stunned creatures | Use a distinct temporary stun pose and recovery cue; do not reuse the trapped-body safe-footing presentation. |
| Treasure | A recognizable silhouette and restrained highlight separate pickups from decorative cargo and alien props. |
| Scanner | Distinguish readiness, a successful pulse, and interference. Reveal a carrier highlight only when a successful pulse reaches it. |
| Ladders and suspended lines | Clear attachment points, usable lengths, and unsupported ends support quick traversal decisions. |
| Dangerous drops | Preserve visible landing surfaces and the height markings and warning signs established in the opening fall lesson. |
| Revealed exit | Clearly show the completed ladder or opened wall and its usable route while pursuit continues. |

Keep particles, glow, and foreground motion brief and localized. Effects must not conceal the terrain, create false footing, or make treasure locations unreadable. Exact colors, effect durations, and intensity require prototype testing.

## Animation

### Responsive Movement

Use expressive poses and readable transitions that support the established controls. Finn should accelerate and stop visually with his responsive movement; decorative anticipation and recovery must not add input delays. Preserve his anatomical equipment placement when facing either direction: melting gun on his left hip, scanner on his right, with the gun barrel inside its holster when stowed.

Prioritize these animation states for the first playable set:

- Finn: idle, run, jump, fall, safe landing, ladder attachment/climb/hold, suspended-line grab/shimmy/dangle/release, melt left/right, scan, and defeat.
- Wildlife: pursuit, direction changes, ladder and line traversal, falling, long-fall stun/recovery, trapping, treasure drop, and release as terrain reforms.
- World objects: tile melting/reformation, treasure collection, scanner feedback, and exit activation.

Melting left or right must read correctly regardless of Finn's facing direction. Scanning must work visually while moving. Ladder and line poses should show clear hand contact; catches that reset fall distance should be easy to recognize. Reformation must communicate its safe upward displacement separately from lethal creature contact.

### Expression and Dialogue

Finn's confidence, surprise, irritation, and relief support the chase. Juno's enthusiasm, affectionate teasing, and comic reactions support her remote-contact role. Present their short between-world exchanges through readable text and expressive portraits, accompanied by brief vocal reactions. Exchanges remain skippable.

### Defeat and Retry

Use a **brief cartoon defeat**: a startled reaction, quick tumble or collapse, and short sound or musical sting, with no gore. Distinguish creature contact from a fatal landing so the player can understand the mistake. Keep the sequence within the established approximately one-to-two-second automatic retry target when lives remain; presentation must not extend the reset.

Detailed animation methods, frame counts, and shared character proportions will be chosen through prototype readability tests. The visual direction does not yet commit production to a particular animation technique.

## Music and Sound

### Musical Identity

Use **science-fiction adventure music** built from rhythmic synths, lively percussion, and memorable adventure melodies. Support anticipation and momentum while leaving room for the sounds needed to make quick decisions. Suspense should feel adventurous and energetic, consistent with the lighthearted setting.

Use **steady world tracks** during play. Keep a consistent energetic loop rather than adding layers based on nearby threats. World-specific textures can distinguish dusty, tropical, icy, and alien locations while recurring melodic ideas connect the journey. Exact instrumentation and track counts remain production decisions.

Use short cues for death, exit reveal, and level completion. The exit-reveal cue signals the final escape opportunity; reserve the full completion payoff for crossing the exit alive. Loops should remain comfortable through repeated attempts and avoid long intros that restart on every death.

### Sound Effects and Feedback

Combine tactile boots, clothing, ladders, and machinery with distinctive electronic tool sounds. Wildlife should sound scrappy and alien, with readable movement and expressive reactions. Keep frequent sounds concise and varied enough to avoid fatigue.

| Event | Audio direction and purpose |
| --- | --- |
| Movement and traversal | Light footsteps, ladder contact, line movement, and landings reinforce contact with surfaces without dominating the mix. |
| Valid melt | A short electronic discharge and material-melting response confirm the action and its target. |
| Invalid melt | A distinct restrained failure sound matches visible feedback. |
| Tile reformation and creature release | A recognizable rebuilding sound and clear release cue support the visual timing. Avoid an overwhelming wall of overlapping cues. |
| Trapping and dropped treasure | A brief creature reaction and pickup landing sound communicate the temporary opportunity. |
| Scanner success | A clear pulse and reading response, with visual location information carrying the meaning. |
| Scanner interference | A distinct electronic sputter or static cue, paired with visible failure feedback, so failure cannot be mistaken for a successful empty reading. |
| Treasure collection | A satisfying short collection sound; any recovery-bonus accent occurs only after the player collects the treasure. |
| Exit reveal and completion | Separate cues distinguish an available escape route from a successful clear. |
| Defeat | A brief reaction and sting that make the setback clear and leave space for the quick retry. |

Audio must preserve concealed-treasure uncertainty. Do not give treasure-carrying creatures identifying jingles, vocalizations, or continuous positional cues. Scanner feedback must not disclose information before a successful ping reaches its target.

### Voices and Ambience

Use **text with short vocal reactions**, rather than fully recorded dialogue. Laughs, sighs, surprised sounds, and brief exclamations give Finn and Juno personality. Keep all dialogue meaning in the readable text, and avoid frequent gameplay vocalizations masking important cues. Voice casting and the reaction library remain TBD.

Ambient sound reinforces the outposts: wind and loose metal in dusty areas, foliage and distant wildlife in tropical spaces, and cold wind and structural creaks in icy facilities. The repository can introduce restrained unfamiliar tones. Ambient details should suggest place without imitating critical scanner, reformation, or exit signals.

### Mix and Accessibility

Prioritize immediate gameplay feedback over music and ambience. Music and effects should leave dialogue text and its short reactions easy to follow. Limit repeated overlapping effects so multiple creatures and reforming tiles remain understandable.

Pair important audio cues with visible feedback so rules remain understandable with sound muted. Preserve silhouette and shape cues when colors are difficult to distinguish. Provide separate music, effects, and voice volume controls; their interface presentation belongs in [Interface and Accessibility](interface-and-accessibility.md).

## Prototype Review

- Check Finn, predators, pickups, usable terrain, and decorative props at the intended gameplay scale and in motion.
- Verify that trap surfaces, active creatures, fall stuns, and tile reformation are distinguishable on every difficulty.
- Confirm that artwork and audio never reveal concealed treasure outside the approved scanner and drop behavior.
- Test movement and action animation against responsive controls, including melting behind Finn and scanning while moving.
- Evaluate the music and repeated effects over full attempts and quick retries, including the 4–7 minute clear target.
- Test critical cues with sound muted and with reduced color distinction.
- Finalize shared proportions, palettes, predator species design, animation technique, and audio asset scope after these checks.
