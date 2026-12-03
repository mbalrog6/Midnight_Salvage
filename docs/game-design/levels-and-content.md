# Levels and Content

[Back to the GDD index](README.md)

Status — Draft

## Level Structure

### Compact Scrolling Outposts

Each level is a handcrafted outpost with a compact layout that may extend beyond one screen. Routes and upcoming movement should be readable through the layout and camera framing. Exact dimensions and camera behavior will be tested in the prototype.

Before the first attempt at an outpost, show a brief full-layout overview that the player can linger on or skip. Death retries retain the established quick restart. The overview helps players recognize routes before the chase begins, while the scanner reveals creatures carrying concealed treasure during play.

Target a successful clear of roughly 4–7 minutes once the player understands the layout. This is a pacing target, and levels retain the established rule of having no time limit. Test the duration against the cost of a full-level reset and the readability of compact scrolling layouts.

### Routes and Repeatability

Provide several viable collection routes, connected loops, and shortcuts so the player can change treasure order and recover when creatures disrupt a plan. Individual learning challenges can require a particular action within that broader route network.

Geometry, treasure placement, and creature starting positions are handcrafted and repeatable. The initial prototype uses the same layouts and starting counts across Easy, Standard, and Hard. The modes apply their established creature speeds, hole lifetimes, life allowances, and score multipliers.

Each outpost retains the objective of collecting every treasure and reaching the revealed exit. Levels form one continuous numbered sequence, with several outposts sharing a world before a transition to another world. Completion and unlocks follow the [mode-specific progression rules](gameplay.md#mode-selection-and-saved-progress).

### Learning and Difficulty Waves

The first four outposts gradually emphasize movement, traversal drops, trap crossing, and scanner-led recovery. All player abilities remain available from the first level. Gentle pursuit begins immediately, using sparse threats and generous escape routes in the opening levels.

Use short contextual prompts and readable situations to introduce each featured skill. Later challenges combine those skills before an easier outpost begins the next wave, following [Challenge and Progression](gameplay.md#challenge-and-progression).

## Content Types

### Core Level Kit

| Content | Gameplay purpose | Presentation and layout guidance |
| --- | --- | --- |
| Permanent terrain | Defines enduring floors, barriers, and route structure. | Give it a consistent identity distinct from meltable terrain. |
| Meltable tiles | Create temporary holes, escape routes, traps, and crossing opportunities. | Provide clear targeting and reformation cues, plus clearance for entities displaced above reforming tiles. |
| Ladders | Connect elevations and provide controlled descent. | Make unsupported bottom ends readable where continuing Down causes a fall. |
| Suspended lines | Support automatic grabs, shimmying, and deliberate drops. | Show reachable destinations and landing surfaces clearly around drop routes. |
| Relics and treasure | Draw the player through the outpost and determine exit activation. | Arrange risky pickups around usable escape opportunities and place recurring alien motifs on artifacts. |
| Territorial wildlife | Sustains pursuit, conceals treasure, and becomes temporary footing when trapped. | Make movement and trap states readable while preserving concealed treasure until a successful scanner ping highlights its carrier. |
| Exit ladder or opening wall | Creates the final escape route after all treasure is collected. | Make the newly available route recognizable during the continuing chase. |
| Environmental props | Convey the outpost's former work, abandonment, and occupation by wildlife. | Use cargo, signage, repairs, and nests to support the location's story while keeping traversal and threats clear. |

### Opening Wildlife

The opening set uses one consistent pursuer type. It runs along ground, climbs ladders, traverses suspended lines, and drops from edges. Its navigation follows walking routes and falls, giving Finn opportunities to change the chase through jumps across gaps.

Creatures survive any fall distance. Landing after a fall exceeding the player's maximum safe distance, currently eight tile heights, stuns the creature for an initial one second. Tune this duration during prototyping and playtesting using the [fall rules](gameplay.md#death-and-falling).

It uses the established one-treasure carrying limit, concealment, scanner highlighting, trapping, crossing, and treasure-reclaim rules. Its visual species design and detailed navigation behavior will be developed during prototyping. Starting placements should support the featured lesson and keep treasure carriers reachable for recovery.

### World Identity

The opening world uses the dusty frontier theme. Cargo equipment and worn industrial structures form a shared environment kit, while former outpost functions produce distinct route patterns.

Later tropical and icy outposts vary layouts and chase patterns using familiar mechanics. Layered overgrown structures and vertical service routes can give these worlds different spatial identities. Props and backgrounds express climate and local history. The final alien repository provides the narrative destination and follows the same treasure-and-exit objective. See [Worlds and Outposts](world-and-story.md#worlds-and-outposts).

## Level and Content Plans

### First Playable Set

Build and evaluate these four teaching outposts before expanding the campaign. Location labels are working names. Treasure and creature counts are initial tuning targets shared across the three difficulty modes.

| Level | Outpost | Main lesson | Layout brief | Treasures | Creatures |
| --- | --- | --- | --- | --- | --- |
| 1 | Freight Yard | Moving, jumping, and recognizing safe and fatal falls | Broad cargo loops and low jumps lead into a clearly warned drop exceeding eight tiles, with visible intermediate platforms providing a safe descent. One pursuer introduces gentle pressure while giving space to read the first drop lesson. | 6 | 1 |
| 2 | Cargo Transfer Station | Dropping from ladders and suspended lines, and resetting fall distance | Staggered platforms, unsupported ladder bottoms, and suspended-line drop routes teach deliberate release. A taller shaft uses a reachable ladder or line to interrupt descent and create safe stages. | 8 | 2 |
| 3 | Vehicle Repair Depot | Trapping a creature and crossing its body | A service trench includes a required treasure route that needs a trapped creature as footing. Other connected routes allow repositioning and another trapping attempt. | 10 | 2 |
| 4 | Bonded Warehouse | Scanning and recovering concealed treasure | Intersecting storage routes let creatures encounter and conceal treasure. Scanning helps identify carriers, and reachable meltable areas support trapping and recovery. | 12 | 3 |

### Lesson and Story Details

- **Freight Yard** can use abandoned shipping lanes, stacked containers, and nesting material to establish the trade-stop setting. Its first treasure routes teach direction changes, low jumps, and safe landings under gentle pursuit.
- **Cargo Transfer Station** can use loading frames and hanging cargo lines to explain the vertical routes visually. Place landing surfaces where players can understand the outcome of releasing a ladder or line.
- **Vehicle Repair Depot** can use service pits and repair platforms to make its trap-crossing challenge feel like part of the location. The player should be able to lure a pursuer back and recreate the crossing after a missed opportunity.
- **Bonded Warehouse** can use storage compartments, damaged labels, and repeated artifact markings to advance the visual mystery. Give creatures opportunities to pick up treasure through normal behavior and provide routes for scanner-led recovery.

### Teaching Fall Danger

In the Freight Yard, introduce a safe drop before presenting a visibly deeper service shaft. Numbered tile-height markings and a damaged but legible safety sign establish the shaft's depth. Show the landing area and a route of intermediate platforms clearly before the player commits to descending.

Recognizing the dangerous drop and choosing a safe descent forms part of the required route. The direct fall exceeds eight tile heights and is a clearly warned mistake. Position the first pursuer far enough away to give the player time to read the situation and choose a route.

Show this brief contextual prompt near the shaft's edge.

> Watch your drop! Landing after falling more than 8 tiles is fatal. Catch a ladder or suspended line to break your fall.

Reinforce the lesson in the Cargo Transfer Station with a taller shaft containing a reachable ladder or suspended line partway down. A successful catch arrests the fall and resets its distance, allowing the player to descend in safe stages. Place each intended landing within eight tile heights of the preceding fall start or catch, following the [fall-distance rules](gameplay.md#death-and-falling).

Use a short contextual reminder at this encounter.

> Catch to reset your fall distance.

### Expansion Roadmap

| Phase | Planned content | Purpose |
| --- | --- | --- |
| Opening prototype | The four dusty-world teaching outposts above. | Establish compact scrolling, pacing, readable traversal, trapping, scanner recovery, and difficulty-mode tuning. |
| First combined challenge | A dusty-world finale combining the opening lessons. | Test mastery through interacting routes and pursuit before leaving the first world. |
| Next difficulty wave | A gentler introductory tropical outpost. | Reintroduce familiar skills in a new setting and provide a difficulty dip after the finale. |
| Later expansion | Additional tropical and icy outposts with distinct layouts. | Develop increasingly complex situations with the established toolkit and environmental storytelling. |
| Final destination | The forgotten alien repository. | Bring the recurring relic patterns to their destination and finish with the established collection-and-escape objective. |

Total world and level counts remain deferred until prototype results establish pacing and production effort. Counts for the dusty finale and later outposts will be planned after evaluating the opening set.

### Prototype Evaluation

Evaluate the opening set across all three difficulties using these layout checks.

- Upcoming routes and landing surfaces are readable in motion and supported by the initial overview.
- Successful clears approach the 4–7 minute target without repetitive traversal, and full-level retries remain engaging.
- The intended safe-fall routes respect the eight-tile threshold, including ladder and line catches that reset fall distance.
- Players encounter the fatal-drop warning and can see a safe route before committing. Verify that they understand that exactly eight tiles is safe, more than eight is fatal, and successful catches reset the distance.
- Required trap crossings can be recreated after a missed timing opportunity, with space to lure and trap a creature again.
- Treasure remains recoverable when creatures carry it, drop it, or reclaim it. Scanner interference and highlight timing allow the recovery lesson to remain understandable.
- Reformation provides the required clearance above tiles, and active creatures crossing trapped bodies remain readable threats.
- The shortest hole lifetime and fastest pursuit on Hard still leave usable escape and collection opportunities.
- Props communicate the outpost's history while the terrain, creatures, treasure, and exit remain easy to distinguish.

Adjust dimensions, routes, treasure counts, and starting placements from those findings before committing to the full campaign scope.
