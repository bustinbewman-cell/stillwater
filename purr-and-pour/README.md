# Purr & Pour

A cozy pixel cat cafe in a snowy mountain village. One HTML file, no libraries. A sister to Stillwater.

Flip the door sign, tap a guest, tap the ingredients in order. Look after the cats, feed strays at the door, decorate, and build
a bakery, a reading lounge and a cat attic. There is no way to lose: quick cups earn tips, slow ones cost nothing.

Everything worth changing is in section 1, "TWEAK ME", of `index.html`:

* `CONFIG`: pace, tips, how fast cats and people bond, when strays come.
* `RECIPES`, `ROOMS`, `THINGS` (furniture), `START` and `GIFTS` (what stands where at the beginning).
* `GUESTS`: the regulars, how they look, and what they say on each visit. `LETTERS`: Mom's letters.
* `COATS`, `STRAYS`, `SHELTER`, `JOBS`: the cats.

Cats decide for themselves. Six laps with the same regular, and a cat wants to go home with them. Enough love for the cafe first,
and it stays for good. `bond` works out which cats are friends.

The sky follows the real clock and the month. To try other times: `?hour=21&month=7&weather=storm` (`clear`, `snow`, `rain`, `storm`).

Everything is painted by code: `Sheet` in section 2 is the painter, cats and people are jointed figures (section 3), furniture is in
section 4, the landscape and the house in section 5. Sounds and music are played live (section 8).

Raise `VERSION` with every update, so that installed copies refresh themselves. Lettering: Jersey 10, see `FONT-LICENSE.txt`.
