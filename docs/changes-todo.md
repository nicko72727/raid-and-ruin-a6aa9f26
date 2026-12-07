# Change list

Logged 6 Dec 2026 while playtesting on iPhone (Home Screen app, landscape). Status below, updated 7 Dec 2026. Source of truth in HQ: `_projects/261206-raid-and-ruin/_roadmap.md`.

1. [DONE 7 Dec: troops stand around camps; undeployed troops stay in your army, tested] Trained troops should appear (visibly) in army camps while owned, e.g. before a raid, and any troops not deployed during a raid should return to/appear in the camps afterwards.
2. [DONE 7 Dec: scouting shows the real enemy base with the raid panel beside it (traps stay hidden); needs your thumbs] Scouting a raid: show the enemy base itself (Clash-style) instead of just the stats and loot available (loot can still show as an overlay).
3. [FIXED 7 Dec, tested in a simulated pinch] Raid: do not deploy troops when I am pinching/zooming in or out (zoom gesture should never register as a deploy tap).
4. [DONE 7 Dec, tested in a simulated phone; needs your thumbs] Tapping a collector with loot ready should collect it straight away (no menu). Tapping any building should select it and show a bottom-of-screen action bar (Info, Upgrade, etc.) like Clash, instead of opening the full menu.
5. (Bot raids already exist, so nothing to add; real-player raids parked for later, needs a backend.)
6. (Replays of bot raids already exist: 📜 log, ▶ Replay. Nothing to add unless it is broken or hard to find; Nick to confirm.)
7. [DONE 7 Dec, earned shields only, tested in sims] Shield system like CoC: a protection shield after being raided (and optionally a guard/shield purchase), which drops if I attack.
8. [CHANGED 7 Dec, not reproduced in sims: walls now cost much more to path through for troops not after walls] BUG: Ogre (confirmed by Nick; he has not unlocked Ironhide/Titan yet, which share target:def so likely the same) attack walls when they should only go for defences. Check wall-blocking/pathing logic: they likely hit walls when blocked in their path.
9. [DONE 7 Dec, tested with simulated drags; needs your thumbs] Edit mode like CoC to make designing a base much easier (e.g. toggle to move/rearrange buildings by drag, easy wall placement, save/load layouts). Nick confirmed all three.
10. [FIXED 7 Dec: only barracks not being upgraded count] BUG: a barracks that is in use (my read: being built/upgraded) cannot train troops, so it should not count toward the faster-training bonus either. Confirm with Nick what "in use" means.
11. [DEFENSIVE FIX 7 Dec, needs a phone test: pointers reset and canvas re-measured after rotating] BUG (mobile): rotating the screen sometimes breaks the buttons so nothing can be clicked. Likely resize/orientationchange handling (canvas size, overlay or safe-area layout). Need to reproduce: which device/browser, Safari tab vs Home Screen app.
12. [DONE 7 Dec: portrait overlay, battle pauses behind it, needs a phone test] Force landscape (Nick plays the iPhone Home Screen app in landscape; portrait looks bad). Aim: also removes the rotate bug in #11. Note: iOS ignores the manifest "orientation" setting and the JS orientation lock, so the realistic option is a "rotate your phone" overlay when in portrait that blocks the game, plus making sure the layout re-sizes cleanly. Keep #11 open until tested on the phone.

# Change list, batch 2

Logged 7 Dec 2026 while playtesting, plus findings from the balance sim (`tools/261207-balance-sim.js` in HQ, runs this file's real game code headless). All fixed 7 Dec 2026. Pacing target from Nick: the whole game maxes out in about 14 days of regular play.

1. [NO CHANGE] Raid targets looked like Keep 4-5 maxed bases. Turned out to be judged by the buildings; matchmaking works as coded.
2. [DONE] Arcane Spire splash too strong early: damage cut by about 25% (24-68 → 18-50 per level), so it no longer one-shots Archers or melts Ogres.
3. [DONE] 📋 "to max" button: every building, wall, troop, spell and hero still to upgrade at this Keep, as icons with counts, plus the total gold/mana left. Tap a building to jump to it.
4. [DONE] Fireball too strong: now 300 damage at L1 (was a flat 720), growing to 600 at L5 through Lab research. Softens defences instead of deleting them.
5. [DONE] Skyshot unlocks at Keep 5 (was 4), same Keep as Balloons; still reaches L6 at Keep 8.
6. [DONE] Spell research in the Lab: Fireball, Mend, Fury, Quake and Freeze each have 5 levels. Shadow spells don't level.
7. [DONE] Economy: costs rescaled per Keep (separate gold and mana tables, `ECON`), so a regular player maxes in about 14 days instead of 89. Late wall levels cut hardest (Keep 8 walls were 87% of all gold).
8. [DONE] Lab level 4 (and 2, 6, 8) unlocked nothing. Every Lab level now raises the troop cap and/or the spell cap.
9. [DONE] Mid and late raids were nearly unwinnable. Troops now have 8 levels (was 5), building HP grows 19% a level (was 22%), and Keep 8 gets a fifth Army Camp. Sim: same-keep raids now land 1-2.7 stars with a sensible army.
10. [NO CHANGE] Build and research times are short; Nick is happy with the speed.
11. [DONE] Raiders used troops from too high a Barracks level (e.g. Mages from Keep 4 raiders). They now use the Barracks level a player at their Keep can have, and troop levels follow the new Lab caps.
