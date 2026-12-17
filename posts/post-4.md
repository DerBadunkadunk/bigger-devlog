---
title: How I built BIGGER!
slug: post-4
order: 4
draft: yes
kicker: Post 4 · The whole jam
dateline: Nov 15, 2026
standfirst: TODO: one line on the whole jam, in your words (for example: four days, a 3D falling-sand sim, four scenes and a sandbox, made with AI agents, submitted with hours to spare).
hero: D10-1151-video-v1-car-blast.jpg
hero_alt: A voxel car explodes in front of an orange brick building as a stuntman in a yellow suit walks past on the left.
hero_caption: Scene 1's car gag, from the gameplay video.
---

::: todo
Write in your own words; the prompts are only there to get you started. Facts: `docs/devblog/post4-facts.md` (section numbers below). About 1,500 words in all; the budget for each section is in its heading's note. Delete every todo block and TODO line as you go: the build refuses to publish while one is left.
:::

TODO: The hook (~150 words). What BIGGER! is, in two or three sentences, and why you made it. Then the links: the game on itch (https://derbadunk.itch.io/bigger) and the gameplay video (https://youtu.be/UpNkFQQbOu4). Facts §1, and your theme answer in the DEVLOG's "BIGGER! is submitted" entry.

## Wednesday and Thursday: sand, then a third dimension

::: todo
~300 words. Facts §1 "Wed night + Thu" and §5 items 1–3. Prompts: the first sand on screen and the water that fell in stripes; why you turned down all three 2D looks (your own words are in the fact sheet, §6); what the loop is (brief, Prep, ACTION, CUT); the first full take scoring 0 stars. Link Post 1: https://derbadunkadunk.github.io/bigger-devlog/post-1/
:::

::: pair
![Two looks side by side: the falling-sand sim drawn flat in 2D, and the same sim as pixel tiles inside a 3D set.](media/D1-0155-pixels-in-3d-AB-sheet.jpg "TODO: caption (the two looks; the pixel tiles in 3D won).")
![The first CUT card: the take's report with no stars.](media/D2-0321-first-cut-card.jpg "TODO: caption (the first full take: 0 stars).")
:::

## Friday and Saturday: the finale, and making it look like a film set

::: todo
~350 words. Facts §1 "Friday" and "Saturday", §5 items 7–8, §6. Prompts: Scene 4 and the train you picked past the recommendation; the look (icons, the CUT band, the painted backdrops you added); the asset review (the weld, not the cut); the new stuntman; the iron girder in every scene. Link Posts 2 and 3: https://derbadunkadunk.github.io/bigger-devlog/post-2/ and https://derbadunkadunk.github.io/bigger-devlog/post-3/
:::

![The Gulch in the Director's Cut: the town and the trestle go up in slow motion.](media/D10-1344-loop-scene4-gulch-slow-mo.mp4 "TODO: caption (the finale in the Director's Cut's slow motion).")

## Sunday: shipping it

::: todo
~250 words. Facts §2. Prompts: the balance pass and the hay-bale hop; the "first-blast hitch" that wasn't; the Shipping zip; the video (the recorder that recorded nothing, your v1 over v2); the itch page and the submission, with hours to spare.
:::

![Scene 2: a charge bursts the water tank and the flood pours into the saloon.](media/D10-1344-loop-scene2-tank-flood.mp4 "TODO: caption (Scene 2's flood).")

## How I worked with AI

::: todo
~250 words. Facts §4. Prompts: what you did and what Claude did; questions first, each with a recommendation; a second model reviewing designs before they were built; planted bugs to prove the tests work; Claude never posts, pushes, uploads or submits for you. Say it plainly, as Posts 1–3 do.
:::

::: numbers | By the numbers, the whole jam
4 + 1 | scenes, plus The Back Lot
128 × 48 × 64 | cells in the sand volume, 10 cm each
13 | materials in the sim
59 | automated tests, all passing
19 | planted bugs caught in one Thursday pass
113 | Diversion commits (the game)
201 | git commits (tooling and this log) TODO: recount before publishing
28 | packaged Windows builds
236 | captures in the raw log
554 MB | the submission zip
49 s | the gameplay video
4 h 47 min | to spare at submission
:::

## What broke, and what I'd do differently

::: todo
~200 words. Facts §5 and §7. Prompts: pick two or three failures (the tank standing on one leg, the untextured lead, the weld, the recorder); then the retrospective in your own words: what worked with agents and MCP, what didn't, what you'd do differently. End with what's next for BIGGER!, if anything.
:::

![The Scene 2 water tower with three legs blown, still standing on its own water.](media/D3-1524-scene2-tank-on-one-leg.jpg "TODO: caption (the tank on one leg).")

::: box | The tools
TODO: the final tool list, from the fact sheet §7 (the same list as the jam form): Unreal Engine 5.9 with Epic's Unreal MCP; Claude Code with Claude Opus 5.5, Fable 5.2 and Sonnet 5.5; Hyper3D Rodin; Meshy; ElevenLabs; Diversion; Blender; Aseprite; ffmpeg; Python.
:::
