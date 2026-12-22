# Crumb Ledge

Bean waddles under a ledge of rude pigeons with a cupped bowl, catching the crumbs they drop and dodging the stuff they shouldn't have dropped.

**What it's for:** Weekend game jam entry. A one-screen arcade catcher, answering the wish for something quick, playable in under a minute and nothing like the rhythm games.

**Who it's for:** Visitors on beans.land and other jam players, opening it for a 60-second round between other jam entries, then going again to beat their best.

**What's out there, and the gap:** Plenty of falling-object catchers exist: Catch the Falling Objects and Fruity Falling Objects on Google Play, Tom &amp; Jerry: What's the Catch? on 8Games, and Falling Thingies on Alakajam, where a reviewer said the idea has been done plenty of times. None use pigeons, crumbs or a ledge. Falling Thingies was also criticised for hidden health and rare bonus items. Mine keeps hearts always visible, gives pigeons a visible wind-up so drops are fair, and makes the bonus bread slice arrive on a schedule. The idea is common, so the character and tells have to carry it.

**What kind of app:** Game: arcade catcher (one screen, keyboard and touch)

**The loop:** Slide Bean left and right under the ledge to catch falling crumbs in the bowl for points and combo, dodge bad drops, and survive the 60-second round with as many crumbs as you can.

**What builds up:** Saved best score, the last five runs with best combo, and a new-best banner. Difficulty also ramps within each round so each run is different.

**How it looks:** Warm, hand-drawn dusk-street look with chunky shapes: a crooked brick ledge, fat grumpy pigeons, and a small spotted Bean in a green cloak holding a cupped bowl. Crisp, readable crumbs with strong contrast against the background.

## Milestones
1. Playable core: Bean and bowl move left and right, one pigeon drops crumbs, catches score, misses are counted, 60-second timer ends the round with a score
2. Make it a game: multiple pigeons, golden crumbs, combo, bad drops, lives hearts, game over and restart, saved best score
3. Make it feel good: drawn art for Bean and pigeons, wind-up tells before drops, difficulty ramp, bread slice bonus, sound effects and mute
4. Polish for the jam: title screen with best and last runs, touch controls, results screen, and tuning after playing it many times myself

**Open it:** https://bean-bengal.github.io/crumb-ledge/

## What it does so far
- [x] Move Bean left and right with a bowl
- [ ] A pigeon on the ledge drops crumbs
- [ ] Catch crumbs for points
- [ ] Misses are counted
- [ ] 60 second timer ends the round with a score
- [ ] Multiple pigeons
- [ ] Golden crumbs and combo
- [ ] Bad drops and hearts
- [ ] Saved best score
- [ ] Sound and mute
- [ ] Title screen and touch controls

## Versions
- **v1** Fixed the crash: draw ran before start had filled in the data, so crumbs was undefined. State is now created by one reset function that start, update and draw a (broke when run: when it ran in a real browser, it threw: Cannot read propert; fixed)

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
