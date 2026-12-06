# Change list

Logged 6 Dec 2026 while playtesting on iPhone (Home Screen app, landscape). Status below, updated 7 Dec 2026. Source of truth in HQ: `_projects/261206-raid-and-ruin/_roadmap.md`.

1. [DONE 7 Dec: troops stand around camps; undeployed troops stay in your army, tested] Trained troops should appear (visibly) in army camps while owned, e.g. before a raid, and any troops not deployed during a raid should return to/appear in the camps afterwards.
2. [DONE 7 Dec: scouting shows the real enemy base with the raid panel beside it (traps stay hidden); needs your thumbs] Scouting a raid: show the enemy base itself (Clash-style) instead of just the stats and loot available (loot can still show as an overlay).
3. [FIXED 7 Dec, tested in a simulated pinch] Raid: do not deploy troops when I am pinching/zooming in or out (zoom gesture should never register as a deploy tap).
4. [DONE 7 Dec, tested in a simulated phone; needs your thumbs] Tapping a collector with loot ready should collect it straight away (no menu). Tapping any building should select it and show a bottom-of-screen action bar (Info, Upgrade, etc.) like Clash, instead of opening the full menu.
5. (Bot raids already exist, so nothing to add; real-player raids parked for later, needs a backend.)
6. (Replays of bot raids already exist: 📜 log, ▶ Replay. Nothing to add unless it is broken or hard to find; Nick to confirm.)
7. Shield system like CoC: a protection shield after being raided (and optionally a guard/shield purchase), which drops if I attack.
8. [CHANGED 7 Dec, not reproduced in sims: walls now cost much more to path through for troops not after walls] BUG: Ogre (confirmed by Nick; he has not unlocked Ironhide/Titan yet, which share target:def so likely the same) attack walls when they should only go for defences. Check wall-blocking/pathing logic: they likely hit walls when blocked in their path.
9. Edit mode like CoC to make designing a base much easier (e.g. toggle to move/rearrange buildings by drag, easy wall placement, save/load layouts). Nick confirmed all three.
10. [FIXED 7 Dec: only barracks not being upgraded count] BUG: a barracks that is in use (my read: being built/upgraded) cannot train troops, so it should not count toward the faster-training bonus either. Confirm with Nick what "in use" means.
11. [DEFENSIVE FIX 7 Dec, needs a phone test: pointers reset and canvas re-measured after rotating] BUG (mobile): rotating the screen sometimes breaks the buttons so nothing can be clicked. Likely resize/orientationchange handling (canvas size, overlay or safe-area layout). Need to reproduce: which device/browser, Safari tab vs Home Screen app.
12. [DONE 7 Dec: portrait overlay, battle pauses behind it, needs a phone test] Force landscape (Nick plays the iPhone Home Screen app in landscape; portrait looks bad). Aim: also removes the rotate bug in #11. Note: iOS ignores the manifest "orientation" setting and the JS orientation lock, so the realistic option is a "rotate your phone" overlay when in portrait that blocks the game, plus making sure the layout re-sizes cleanly. Keep #11 open until tested on the phone.
