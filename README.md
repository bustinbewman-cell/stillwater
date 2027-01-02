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
the bank, and the moon and stars at night. The waves bend all of it. Sun and moon are round discs in the water (`sunNow`, `moonNow`), seen from straight above.

Winning a fight takes one thing: hold to reel, let go while the ring is red. The rod leans the right way by itself
(`assist` in `FIGHT`), and steering makes it quicker. The words "Hold!" and "Let go!" can be switched off in the Journal.

## The pixels

Since 3.0 everything is drawn in pixels. `PIXEL` ("TWEAK ME" follows it in section 2) sets how large they are: `lake` at the lake and the sea, `home` in
the cabin, `tank` in the aquariums. The picture of the lake is always painted whole; the camera only decides which part of it you see. Nothing is a filter over an old picture:

- The land is a map in which every pixel holds the number of one ink (`INKS`: one colour for each season). Grass, flowers and reeds are drawn with GPU
  instancing and sway in the wind.
- The water has sixteen shades between six colours (`BANDS`, for morning, day, evening and night). Its waves are a real simulation. Six photographed skies
  (HDRI) are mirrored in it, with the trees of the shore, the moon and the stars.
- Fish and water act on each other: fish push waves, strong waves carry fish, leaves and ducks away (`surges`), lily pads rock, rings bounce off the dock.
- Fog and rain have depth, wood gets wet, and light stays soft on top of the hard pixels.
- The cabin and the aquariums are lit in steps, with dark lines round things. The gravel is made of procedural noise, grain by grain.
- The sky follows a plan (`skyPlan`), so the forecast under the coin sign is always right.

Narrow screens: the lake is wider than the glass there, so that it stays round, and nobody swims past the edge. `--rt`, `--rr`, `--rb` and `--rl` in the
styles are what the phone keeps for itself. The Duo has its clock in one corner only, so buttons further down use the full width (`--side`).

## The cabin

An old log cabin, cut open like a dollhouse. Pinch to zoom, drag to look around, tap a lamp to switch it, tap a kitten to stroke it, flick the
blue mouse, brush the snow off the roof. Everything in it is a formula: the graphics chip works each room and each piece of furniture out once, as a
picture of its colours and one of its shape, and then fire, lamps, sun and moon light them live, with shadows on the walls (`homeGL`).

* `roomPrices`, `kittensAtLake` and `mealLasts` in `CONFIG`: what rooms cost, whether the kittens come along to the lake, how long a meal does you good.
* `ROOMS` and `THINGS`: the rooms and the cabin's own furniture (free). `HOME_MOODS`: snowy night, rainy evening, sunny morning, or just as at the lake.
* `snowfall`: snow with real thickness on every roof and on the ground. It piles up, melts around the chimney and slides off in slabs.
* `KIT` is the kitten itself, a skeleton with fur, seen from the side at home and from above at the lake. `kits` is what Yahtzee and Battleship do
  at home, `paws` what they do on the dock, on the boat and on your hat.
* `ground`: a height and depth map of every room, made from the same formulas that draw the furniture. It tells the kittens what carries them, where there is room
  to lie down and what stands in their way; gravity does the rest. New furniture is on the map by itself.
* `swing`: a pendulum for things that hang. `hanging`: a chain of links that reaches up to the ceiling, with a weight at its end; `hang` in `THINGS` says where the ring sits.
* `CAFE`: furniture from the sister game Purr & Pour, the same drawings dot by dot (`purr`), with a relief so that fire and lamps fall on them (`homeGL.drawn`).
  `price` 0 is free, `earn` names the mission that brings it, `lie` and `sit` are the places where a kitten fits.
* `WALLS`, `FLOORS`, `WINDOWS`: what every room can be dressed in. Copy a line, change its colours, and it is in the drawer. `CLOTH_OF`: which of the cabin's own things can be dyed.
* `SITES`: where rooms of your own can go (beside, on top, or dug into the hill). `freeRooms` in `CONFIG` is what the first, second, third and fourth one cost.
* `RECIPES` and `COOK`: what you can cook, step by step, and the things on the table. A meal gives a small bonus for a while (`fed`).
  `camp` is the campfire on the bank; it looks for a free spot on every screen.
* `TUNES`: the records, as lists of notes, written for this game. `HATS`: the hats.

Moods: `HOME_MOODS` in "TWEAK ME". Each is a season, an hour, the weather, and what else is in the air (leaves, petals, fireflies, northern lights).
Their little pictures are painted from the same numbers. `MOOD_MIX` holds the choices for a mood of your own.

Seasons at the cabin: the meadow never changes its height, snow is a layer on top of it and comes and goes in patches. `seasonChange` in `CONFIG` is how
many seconds a new mood takes for that, `gableWindow` picks the round window (4 is the glowing one), `roofStyle` the covering of the roof, `roomPrices` are
the prices of the rooms.

Endless snow: in a snowy or stormy mood it never stops. Trees and fence sink in, then the cabin itself, and the smoke keeps a shaft open above the chimney.
`snowfall.pack` is how deep it lies, `snowSpeed` and `thawSpeed` in `CONFIG` how fast it comes and goes. The wind carries it to the sheltered side, slabs that
slide off a roof really land on the heap, and the kittens dig tunnels that stay until the thaw (`burrow`, `digSpeed`): paw by paw, and every
part of their body keeps inside what has been dug (`kits.fit`). They leave through a kitty door in the outer wall (`kitty` in the wall's formula, `flap`). On the front roof the snow lies in one
of four ways (`snowfall.way`): even, in tongues, drifted to one side or in patches. Loose snow never stands steeper than it does outside (`slump`),
and a drift can only rise a little above the snow around it (`driftHeight`).

The porch leans on the outer wall with the kitty door, the woodshed on the other side (`PORCH`, `SHED`, `leanTos`). Their roofs are part of the snow like all others. `home.porch` is
what happens there: a swing, a lantern, a feeder with birds. What hangs on the gable changes with the season (`gableDeco`). Behind the forest stand soft mountains (`PEAKS`, worked out
once while you fish) and a village whose windows glow at night.

Nothing falls below the line where the snow lies: the `FALL` shader works out the same top edge as the snow itself (`lies`, `heap`).

The aquarium in the trophy room is a picture of your Cottage Tank (`gallery.twinStep`), taken again whenever something in it has changed.

Weather stays outside. Indoors you hear the rain on the roof and the panes, and the fire; the "Sounds" tab mixes them.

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

How each species looks (fins, markings, shine) is in `LOOKS`. The outlines stand in `PLANS`:
seventeen points along the back, seventeen along the belly, then every fin. For 70 species they come from outlines measured on
photos of real fish, for 36 they were set by eye, and the four rays keep their own flat bodies. `SKINS` holds the skins made from photos,
and `CREDITS` says whose photos they are.
The angler is a jointed figure (`FIGURE`, `moveAngler`, `drawAngler`), and the boat rides the waves (`hull`, `moveHull`).
`boatMotion` in `CONFIG` sets how much the boat moves (0 = not at all, 0.35 = calm, 1 = lively). How every rod, reel and line looks is in `ROD_LOOK`, `REEL_LOOK` and `LINE_LOOK`.
Sharks near the surface cut it with their back fin and leave a wake (`finCut`, `drawFins`).

Mouths: `JAWS` says for each build where the mouth is, how far it opens and how open it rests; `OWN_JAWS` holds the exceptions. The lower jaw is a
piece of its own on a hinge. `HEADS` are head outlines from above, `WHISKERS` the threads of the catfishes, `JOINED` the fish with one back fin in two parts.
Field marks that keep lookalike species apart sit in `PLANS`: `tone` (whole body), `wash` (a band of colour on the back, side or belly), `marks` and `scaled`.
The skins are painted over: soft brush shapes, no photo grain, and the photographed fins taken off, because the game adds its own moving ones.
In the aquarium all fish of a tank share one scale (`tankScale`, `tankSmallest` in `CONFIG`).
Real length comes from weight and from how stout each kind is (`STOUT`), so a shark is far longer than a tuna of the
same weight. The giants of the sea have their true weight; `help` in `SPECIES` says how much of it the boat carries,
so your rod can still land them.
Rare colour forms, their odds and their worth are in `FORMS`.
Lettering is Jersey 10, built into the page; see `FONT-LICENSE.txt`.
Raise `VERSION` with every update so that installed copies refresh themselves.

The lake's scenery: `plantForest` and `layForest` grow the trees (they lean away from the middle, which gives the forest its
depth), `paintBank`, `plantEdge`, `paintProps` and `paintMeadow` paint the shore, the fallen log, the beaver lodge and the
old rowing boat. `hazeNow` is the mist at dawn and the low sun.

The animals of the lake live in `WILD`: for each one its hours (`when`), where it comes from (`start`), what it does (`step`),
what a noise does to it (`alarm`), what it means for the fishing (`bite`) and how it is drawn (`low`, `high`). `wild.calm`
rises while you are quiet; shy animals wait for that. `animals` in `CONFIG` sets how often they come and how many at once.
The ducks, frogs and the turtle on the log are always there (`ducksLive`, `frogsLive`, `turtleLives`). A tap near the ducks
throws bread; tapping the otter starts a game of hide and seek.

The live water is a WebGL ripple simulation (section 9b), and the animals and weather are in
section 9c. Phones without WebGL get a simpler 2D lake automatically.

Bait and lures (what each attracts and how it wants to be worked) are in `BAITS`. How the flick
cast feels is in `CASTING`. The overall pace of the world is `worldSpeed` and `waterSpeed` in `CONFIG`.

Rods, reels, lines, hooks, floats and charms are in `RODS`, `REELS`, `LINES`, `HOOKS`, `FLOATS` and `CHARMS`.

The aquarium lives in sections 9d (graphics: fish as lit 3D bodies, water, light), 9e (how the fish
behave, camera, visitors, nest) and 9f (sand and decorations, painted in code). Tanks are in `TANKS`,
the rocks, ledges and plants that belong to a tank in `SCAPES`, decorations in `DECOR`, fish sets in `SETS`, nest colours in `DYES`, and the visitors' coins in `JAR`.
`movers` is the page on which you choose an aquarium for a fish, from the hook, the basket, the list or its card. Lake fish need fresh water and sea fish salt water; only the Reef Edge takes both.
The Reef Edge (`edge`) is one huge open tank that comes with your first big fish. Everything has its real size there, one small fish stands for a little swarm
(`swarm` in `CONFIG`), and every player gets a reef of their own (`growReef`). Its five great decorations are earned through missions.
Fish of `giant` cm and more are big fish: `giants` in `CONFIG` says how many fit in a normal tank and in a great hall, `tooLong` from which length on a fish
only fits in the open tank. `waterMoves` sets how lively the water in all tanks is.
The old branch stands in the gravel and rises out of the water: `PIERCE` says where it goes through the surface, and the
waves (`tide.posts`) and rings there follow from that.
The halls (`giants: true` in `TANKS`) are opened by a mission and then bought for their `price`. Tap the surface to feed.
The little visitors in front of the glass are switched off for now (`tankVisitors`).

Missions are in `MISSIONS`; each one says when it appears, what counts and what it unlocks. Below the list are the
stories in parts (`needs`), notes with a choice (`choice`), what people write back (`says`, `SAYS`) and the small
favours made up on the spot (`JOBS`).

Light and shadow: on the lake, `SUN` and `moveSun` steer the sun, and every tree, rock, reed and the dock
throws its shadow from a painted height map. In the aquarium the fish and decorations are drawn once more
as the light sees them, which gives the shadows on the sand and on each other.

The fishing line is a chain of small links (`cord`): it hangs, drifts, trails behind the fish and bends round a snag.
`boatRipples` in `CONFIG` sets how much the boat stirs the water around it.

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

## Crates for Purr & Pour

In the basket, "Send a crate to Purr & Pour" packs up to eight fish and a note for the sushi place in the sister game. The crate is a code that one copies here and
pastes there; there is no server between the two. Everything is in `crate`. `IDS` is the order both games agree on: when a fish is added to the game, its id goes at
the end there, and its name at the end of `CRATE_FISH` in Purr & Pour. Until then it simply cannot be packed.

The sushi place can send a wish list back, as a code too: "Paste a wish list" in the basket hangs it up (`save.wish`), fitting fish are marked when packing, and every
wish filled brings coins. `readWish`, `match` and `WISH` are in `crate`; the order of `WISH` is the same in both games.

## Photo credits

78 of the 110 fish wear skins made from photos that people shared on iNaturalist under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
or CC0. Each photo was cut out, straightened and recoloured for the game. The same list is in the Journal, under "Photo credits".

* rainbow: [Joshua Smith](https://www.inaturalist.org/photos/10406632), CC0
* brown: [Robert Taylor](https://www.inaturalist.org/photos/15924446), CC BY 4.0
* brook: [Ron Burkert](https://www.inaturalist.org/photos/12356650), CC BY 4.0
* pike: [aarongunnar](https://www.inaturalist.org/photos/10108838), CC BY 4.0
* bass: [Joseph D Kurtz](https://www.inaturalist.org/photos/4202860), CC BY 4.0
* bluegill: [Annika Lindqvist](https://www.inaturalist.org/photos/1966866), CC BY 4.0
* clown: [Dan Schofield](https://www.inaturalist.org/photos/83877717), CC BY 4.0
* yellowtang: [Will Sides](https://www.inaturalist.org/photos/167690701), CC BY 4.0
* bluetang: [Pauline Walsh Jacobson](https://www.inaturalist.org/photos/268161720), CC BY 4.0
* sergeant: [Steve DeGrace](https://www.inaturalist.org/photos/7828796), CC BY 4.0
* raccoon: [Roger Rittmaster](https://www.inaturalist.org/photos/32923189), CC BY 4.0
* parrot: [Jay Brasher](https://www.inaturalist.org/photos/150739439), CC BY 4.0
* perch: [Owen Strickland](https://www.inaturalist.org/photos/36091740), CC BY 4.0
* carp: [Duarte Frade](https://www.inaturalist.org/photos/4274110), CC BY 4.0
* channel: [Eric Knight](https://www.inaturalist.org/photos/594102), CC BY 4.0
* smallmouth: [moxostoma](https://www.inaturalist.org/photos/28382163), CC BY 4.0
* queen: [desertnaturalist](https://www.inaturalist.org/photos/100570488), CC BY 4.0
* emperor: [Robert Taylor](https://www.inaturalist.org/photos/18654079), CC BY 4.0
* trigger: [Jean-Paul Boerekamps](https://www.inaturalist.org/photos/336121772), CC0
* puffer: [Thomas Mesaglio](https://www.inaturalist.org/photos/25688307), CC BY 4.0
* lion: [Natalie Waddell-Rutter](https://www.inaturalist.org/photos/41141612), CC BY 4.0
* walleye: [Joseph D Kurtz](https://www.inaturalist.org/photos/4203115), CC BY 4.0
* salmon: [Rob Foster](https://www.inaturalist.org/photos/30933160), CC BY 4.0
* laker: [Charlie Pavlisich](https://www.inaturalist.org/photos/18358496), CC BY 4.0
* char: [Alison Copeland](https://www.inaturalist.org/photos/311639131), CC BY 4.0
* bonefish: [Pedro Silva](https://www.inaturalist.org/photos/89617889), CC BY 4.0
* grayling: [Johannes Schlagbauer](https://www.inaturalist.org/photos/315159620), CC BY 4.0
* pumpkinseed: [Owen Strickland](https://www.inaturalist.org/photos/23722849), CC BY 4.0
* longear: [Seth](https://www.inaturalist.org/photos/331997421), CC BY 4.0
* crappie: [Hamilton Turner](https://www.inaturalist.org/photos/26260098), CC0
* shiner: [Rose Zappa](https://www.inaturalist.org/photos/5789342), CC BY 4.0
* grouper: [Don Loarie](https://www.inaturalist.org/photos/59899971), CC BY 4.0
* goliath: [Dan Schofield](https://www.inaturalist.org/photos/465630335), CC BY 4.0
* barracuda: [Armin G. Fabritzek](https://www.inaturalist.org/photos/26709565), CC BY 4.0
* trevally: [Rohit Naniwadekar](https://www.inaturalist.org/photos/61705917), CC BY 4.0
* roach: [Olly Morgan](https://www.inaturalist.org/photos/139899281), CC0
* tench: [Andrea Battisti](https://www.inaturalist.org/photos/182544532), CC BY 4.0
* bullhead: [moxostoma](https://www.inaturalist.org/photos/115657310), CC BY 4.0
* bluecat: [Luke Padon](https://www.inaturalist.org/photos/470201806), CC BY 4.0
* wels: [ognevit](https://www.inaturalist.org/photos/390174299), CC BY 4.0
* drum: [Nick Loveland](https://www.inaturalist.org/photos/57428078), CC0
* striper: [Michael Pirrello](https://www.inaturalist.org/photos/100309325), CC BY 4.0
* bowfin: [Brian Gratwicke](https://www.inaturalist.org/photos/106386), CC BY 4.0
* burbot: [Kungsbäck Viewer](https://www.inaturalist.org/photos/304105183), CC0
* rshiner: [skitterbug](https://www.inaturalist.org/photos/202939023), CC BY 4.0
* flying: [Steve Taylor](https://www.inaturalist.org/photos/403671903), CC BY 4.0
* mackerel: [Tom Kennedy](https://www.inaturalist.org/photos/175962687), CC BY 4.0
* mahi: [Alberto Alcalá](https://www.inaturalist.org/photos/235507555), CC BY 4.0
* yellowfin: [Bobby McCabe](https://www.inaturalist.org/photos/302883168), CC BY 4.0
* bluefin: [Kyle Van Houtan](https://www.inaturalist.org/photos/223323636), CC BY 4.0
* stickle: [Ken-ichi Ueda](https://www.inaturalist.org/photos/449001), CC BY 4.0
* darter: [moxostoma](https://www.inaturalist.org/photos/28382152), CC BY 4.0
* dace: [Dean Hester](https://www.inaturalist.org/photos/488560698), CC BY 4.0
* killi: [Tom Kennedy](https://www.inaturalist.org/photos/172007653), CC BY 4.0
* pygmy: [Tom Kennedy](https://www.inaturalist.org/photos/175916299), CC BY 4.0
* musky: [Nancy Tulloch](https://www.inaturalist.org/photos/335900496), CC BY 4.0
* sturgeon: [Josh](https://www.inaturalist.org/photos/22806098), CC0
* alligator: [Eamon Corbett](https://www.inaturalist.org/photos/92372214), CC BY 4.0
* goldfish: [Lee Cain](https://www.inaturalist.org/photos/29205501), CC BY 4.0

Skies: HDRI pictures from [Poly Haven](https://polyhaven.com) (CC0). Lettering: Jersey 10 by the Soft Type Project Authors (SIL Open Font License, see FONT-LICENSE.txt).
