# Stillwater

A calm top-down fishing game in one HTML file, with no libraries.

All game balance (fish, prices, tackle, tanks, missions, the fights) is in the
"TWEAK ME" section of `index.html`.

Fights: section 7. Hold to reel, slide to lean the rod, let go to give line. The fish swims where its nose points and
the line pulls its head round, so you steer a fish instead of chasing a gauge. `FIGHT` sets how hard fights are, as
pairs of [easiest fish, hardest fish]. `MOVES` says how long each move can be seen coming and how long it lasts, and
`ACTS` (section 7) what the fish does in it. `FIGHTERS` lists the signature moves of every species, `CHARACTER` how a
fish's mood changes the way it fights, `DUELS` what each legend does to the lake, and `CAMERA` how far the view moves in.

Water colours: `WATERS` (section 1). Light fades with depth, red first and blue last, and the water's own colour takes its
place, so sand turns to turquoise and then to navy by itself. The surface mirrors the sky: clouds, the reeds and trees along
the bank, the rainbow after rain, and the moon and stars at night. The waves bend all of it.

Winning a fight takes one thing: hold to reel, let go while the ring is red. The rod leans the right way by itself
(`assist` in `FIGHT`), and steering makes it quicker. The words "Hold!" and "Let go!" can be switched off in the Journal.

## The sea

The compass button opens the map. A bay boat (coins, or nine finished missions) takes you to the Coral Lagoon, and new parts for it
open the Reef Edge, the Open Sea and the Trench. There is no steering: every place has its own spot, and while trolling the boat
sails by itself. There are 49 sea species, three ways to fish (cast where the birds dive, let a line down deep, troll), sea missions
and two salt water tanks with coral.

* `PLACES` and `BOAT`: the places, what they need and what the boat parts do.
* `WATERS`: colours, swell and white tops for every place.
* `gloomAt` and `updateVeil`: over deep water a fish is only a shadow and gets clearer the closer you bring it to the boat.
* The animal studio (`solid`, `animal`, `openStudio`): paints every animal feather by feather and lights it from where the sun stands.

Fish on the lake are the same lit 3D bodies as in the aquarium, drawn from above (section 9b). Foam and mud are a small
moving picture of their own, laid over the ripples.

How each species looks (outline, fins, markings, shine) is in `LOOKS` and `BODIES`.
Rare colour forms, their odds and their worth are in `FORMS`.
Lettering is Averia Serif Libre, built into the page; see `FONT-LICENSE.txt`.
Raise `VERSION` with every update so that installed copies refresh themselves.

The live water is a WebGL ripple simulation (section 9b), and the animals and weather are in
section 9c. Phones without WebGL get a simpler 2D lake automatically.

Bait and lures (what each attracts and how it wants to be worked) are in `BAITS`. How the flick
cast feels is in `CASTING`. The overall pace of the world is `worldSpeed` and `waterSpeed` in `CONFIG`.

Rods, reels, lines, hooks, floats and charms are in `RODS`, `REELS`, `LINES`, `HOOKS`, `FLOATS` and `CHARMS`.

The aquarium lives in sections 9d (graphics: fish as lit 3D bodies, water, light), 9e (how the fish
behave, camera, visitors, nest) and 9f (sand and decorations, painted in code). Tanks are in `TANKS`,
decorations in `DECOR`, fish sets in `SETS`, nest colours in `DYES`, and the visitors' coins in `JAR`.
Missions are in `MISSIONS`; each one says when it appears, what counts and what it unlocks.

Light and shadow: on the lake, `SUN` and `moveSun` steer the sun, and every tree, rock, reed and the dock
throws its shadow from a painted height map. In the aquarium the fish and decorations are drawn once more
as the light sees them, which gives the shadows on the sand and on each other.

Live water: section 9h works out the current, the surface and the gravel of the tank on every frame. Fish drag the
water along, plants bend with it, bubbles and curious noses make rings, and gravel heaps up around whatever you put
down. `TIDE` (section 9h) sets how lively all that is. The solid decorations in `SCULPT` (section 9g) are small 3D
formulas the graphics chip carves once; the plants in `PLANTS` are grown leaf by leaf.

How fish swim: section 9e-1. The nose steers and the body follows, so turns run from head to tail, and beats of the
tail take turns with gliding. `SWIM` (section 1) makes all of them livelier, bendier or calmer; `GAITS` gives every
body shape its own rhythm.

What stands in the way: section 9e-0. While a sculpture is carved, the distance to its surface is measured on a small
grid around it. Fish use that to look ahead, to find a clear way round, over or through things, and to rest only where
all of them fits. `swimming.keepOut` has the last word: a body never enters anything solid.

The gravel (section 9h-2) is a bed you can dig in: height, soil and how often the stones were shuffled, for every spot.
Nothing gets lost, and marks stay until something changes them; they are saved per tank, apart from the rest of the save.
`GRAVEL` says how steep it can lie, how deep the soil starts and how deep you can dig. `GROUNDS` and `UNDER` (section 9f)
are the stones on top and the layers below, which stay out of the light. `tank.small` moves everything small: loose
stones, bubbles, foam and drops. `tank.runFilter` is the filter and its current.

The ground in each tank is a heap of small solid stones, described in `GROUNDS` (how many, how large,
how angular, which colours).
