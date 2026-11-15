---
title: The Whole Kit and Caboodle
slug: post-3
order: 3
kicker: Post 3 · Saturday
dateline: Nov 14, 2026
standfirst: Saturday: a closer look at every asset, a new stuntman, a menu you can blow up, a sandbox to play in, and two more tools after midnight.
hero: D9-1726-day9dev-title-1080p.jpg
hero_alt: The game's title screen: a pixel-lettered BIGGER! sign ringed with bulbs over a call sheet on a clipboard, listing the four scenes and The Back Lot.
hero_caption: The new title in the packaged game: the sign lit with bulbs, over a call sheet on a clipboard.
---

Saturday was the last full day of development, meaning I had to really decide what to focus on or change. This was a difficult process, and it is hard to keep your scope realistic. For instance, I wanted our finale to include a moving train you could blow up, but it was just too big a job to risk. Instead, I made sure all the assets look as they should in-game, and added two new tools to the player's kit. I think the new tools are actually a better addition than the train would have been, so keeping within scope made me get creative with the time left.

## Up close

At first it looked like the props weren't cut too far, they were welded. The cleanup welded Rodin's split vertices and threw away its normals, so walls crumpled. Skipping the weld fixed 11 props for free. I hadn't checked the meshes before, or adjusted them, as I wanted to get things placed in the game quickly as a proof of concept.

Rodin generation was a huge help for this, and once we had a more concrete direction, I was able to accurately regenerate assets that still weren't quite right. We were also cutting the triangles in the models too much, leading to broken-looking models. That has since been fixed, and I believe it is a huge boon to the look of the game. Being able to use Claude to quickly adjust and swap textures was instrumental in the process as well, as I was able to quickly determine that textures at 1K were nearly identical in play to 2K, saving us space.

We were also able to regenerate proper models of both a stagecoach and the stuntman trying to survive our scenes. I liked the look of our original model, but his elbows were too small and didn't make physical sense. At first Claude made some adjustments to see if we could fix the model without regenerating it, but I wasn't happy with the results. With the opportunity to regenerate the stuntman, I wanted to look at some alternative options. While these stuntman designs were all interesting in their own right, I felt that our original was the correct sort of idea. With that in mind, Rodin generated three more models in that style for me to choose from.

::: pair
![A tenement's fire escape and a coach's roof rail, raw and in game, textured and in grey; the in-game railings are broken.](media/D9-1930-assetfix-fire-escape-roof-rail-closeups.jpg "Rodin's raw mesh beside the game's, textured and in grey: cut from 500,000 triangles to 25,000, the railings broke apart.")
![The tenement today and at full detail, textured and in grey, with close-ups of the fire escape.](media/D9-1945-assetfix-full-detail-tenement.jpg "At full detail, drawn by Nanite, the fire escape is whole again.")
:::

::: wide
![Eight stuntman designs in a grid beside the game's current lead, each shown front, three-quarter and in grey.](media/D9-2003-stuntman-options.jpg "Eight new stuntman designs from Rodin's High tier, beside the lead we had, each checked for logos front and back.")
:::

![The current lead and a first yellow take, then three more stuntmen in yellow suits, A to C, with close-ups of their heads.](media/D9-2015-stuntman-yellow-options.jpg "Three more in yellow, as I asked (A to C, under the lead we had and a first take I didn't like). I picked C, the 1970s stunt double.")

## The 'Look'

Once the idea for the game had come to fruition, nearly from the beginning, I knew we would have to blow up our title in the menu. The first step was to get "BIGGER!" physically in the game, and then I moved on to finding the best way to explode it over the menu.

Our menus and UI definitely needed sprucing up as well, which was a fairly simple and easy process, thanks to Claude and to knowing exactly what direction I wanted to take them. Once these were in, the game really started to take the shape I had imagined.

Another step in realizing what I had imagined was placing and adjusting all the assets by hand. Every asset outside the play area is now where I want it: I went through each scene and moved and turned whatever wasn't right myself. While doing this, I realized some assets needed to phase in and out, so they weren't blocking the player's view in certain camera shots. I am very happy with how this all turned out.

::: wide
![Two strips of seven frames: the BIGGER! sign blowing apart, first in the middle, then letter by letter.](media/D9-1640-menu-sign-blast-strips.jpg "My idea, tried in the menu's own sim: two charges, then a charge per letter. The whole word goes in about 0.2 s.")
:::

::: pair
![The Settings card on the clipboard: camera shake, four volume sliders, window, resolution, quality and VSync.](media/D9-1707-settings-card.jpg "Settings: camera shake, four volumes, and the display.")
![The pause card: resume, retake keeping the rig, start the scene over, settings, back to the title.](media/D9-1718-pause-card.jpg "Pause holds the take: a paused take ends exactly as one that never stopped.")
:::

![Four frames of a fence in front of a saloon fading from solid to gone.](media/D9-1858-see-through-fade-s2-shot2.jpg "Props you can see through: the rails fade out while the mouse is over them, in the one shot they block.")

::: box | The Back Lot: why a sandbox
With the destructibility and creativity of the game, a full-blown sandbox level where you are free to experiment and test out ideas and tools felt like a no-brainer. It is definitely one of the most fun parts of the game, in my opinion, and it has really inspired ideas for future levels. A scene creator almost seems like a no-brainer as well... hmm.
:::

::: box | Past the freeze: the iron girder
- **My call, added after midnight against the recommendation of Claude:** "it really ups the dynamism of the play." I say.
- **Its own blued-steel colour,** picked on a sheet: plain iron took each scene's metal colour, the car's red or the train's black.
- **Found on the way:** the placement preview had never drawn, since Thursday. It's fixed for every piece now.
- **A twin test caught a hidden difference:** a girder tank cracked on different lines from an iron one. Fixed.
- **Fable 5.2 reviewed it:** no bugs, five risks, all fixed.
- **My play test:** It was immediately fun to use and close to what I imagined, but players needed a way to quickly create flat planes. So Ctrl-drag now lays a whole plate, and a new Iron tank takes one drag for its floor and one click for its walls. 57 tests, all passing.
:::

::: wide
![On a green-screen stage, an iron tank of water and an iron frame; a charge tears the tank open and water floods the floor while the frame stands.](media/D9-0127-girder-blast-clip.mp4 "The girder spike on The Back Lot: a large charge tears an iron tank open and floods the floor, and the frame beside it stands. A silent editor recording.")
:::

::: box | The creek I kept
- **Scene 4's takes wandered from run to run.** Claude traced it: the creek never settles, and Prep runs in real time, so ACTION catches it at a different moment each time.
- **Two steel kerbs would freeze it:** the same rig then scores exactly the same every time.
- **I kept it moving.** It looks more interesting, and the Director's Cut still replays each take exactly.
:::

![A sheet comparing Scene 4's creek as built, always moving, with a version held still by steel kerbs.](media/D9-0054-s4-creek-asbuilt-vs-kerbs-sheet.jpg "Scene 4's creek, as built and with kerbs. As built, it never settles, and I kept it that way.")

::: numbers | By the numbers, end of Saturday
156 | git commits (100 in Post 2)
105 | Diversion commits (67)
57 | automated tests, all passing (49)
25 | packaged Windows builds (15)
4 + 1 | scenes, plus The Back Lot
9 | kit pieces (7)
6 | Rodin models remade or replaced
18 | Claude Code conversations (11)
222 | captures in the raw log (145)
:::

## What worries me

I am the only person who has played the game, and I believe that presents multiple issues for me. First, I think it will be difficult to balance the game, as I have played each level countless times. Without being able to get into the mindset of a first-time player, I am not sure I will use the tools the way they might, with less experience. Secondly, I honestly have no idea if it is fun. I know I love it, but without someone else's eyes on it, there's the potential it is just my ugly little child that only I can appreciate or see the beauty in.

## Next

Balancing, and some changes to wording and text, is all I plan to work on further inside the game at this point. There are some Claude-isms (which are regularly fantastic! - but is not me) and strange things I don't want in the game, and I want to be sure every piece is of my vision. Beyond this, I really hope to cut an interesting and engaging gameplay video to go along with my submission.