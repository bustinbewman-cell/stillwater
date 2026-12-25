# Stillwater

A calm top-down fishing game in one HTML file, with no libraries.

All game balance (fish, prices, rods, reels, the reeling minigame) is in the
"TWEAK ME" section of `index.html`. Reeling difficulty is in `REEL_GAME` and `FIGHT_STYLES`.

How each species looks (outline, fins, markings) is in `LOOKS` and `BODIES`.
Rare colour forms, their odds and their worth are in `FORMS`.
Lettering is Averia Serif Libre, built into the page; see `FONT-LICENSE.txt`.
Raise `VERSION` with every update so that installed copies refresh themselves.

The live water is a WebGL ripple simulation (section 9b), and the animals and weather are in
section 9c. Phones without WebGL get a simpler 2D lake automatically.

Bait and lures (what each attracts and how it wants to be worked) are in `BAITS`. How the flick
cast feels is in `CASTING`. The overall pace of the world is `worldSpeed` and `waterSpeed` in `CONFIG`.
