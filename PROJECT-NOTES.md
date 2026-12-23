# Duck Dash: project notes

Duck hunting for the TV. The phone is the gun: you aim by pointing it, Wii-zapper style. Built by Kevin with Claude, Dec 2026. A sibling of GrindTime Bowling (same pairing and Cast setup).

## Links
- **Game (TV screen):** https://kcq101.github.io/DuckHunt/
- **Phone gun:** https://kcq101.github.io/DuckHunt/play.html?r=CODE (the QR code on the TV fills in the code)
- **TV receiver (Google Cast):** https://kcq101.github.io/DuckHunt/?tv=1
- **Repo:** https://github.com/kcq101/DuckHunt (GitHub Pages from `main`, root folder)

## Google Cast
- Needs its own Custom Receiver app in cast.google.com/publish (no new $5 fee). Receiver URL: `https://kcq101.github.io/DuckHunt/?tv=1`. Application ID: `4D1AA9E0` (set as `CAST_APP_ID` in `index.html`).
- Saving in the console didn't work in the phone layout for bowling; use Desktop site mode or a computer.
- Message namespace: `urn:x-cast:com.grindtime.ducks`. PeerJS peer id: `gtducks-<code>`.

## Shared arcade receiver (Dec 23)
- This page's Cast ID is shared by Kevin's other games. A phone sends `open {game,r}` over PeerJS using the TV's code; the TV shows that game in a full-screen iframe, pauses Duck Dash underneath, and answers `opened {game}`. Only games listed in `GAMES` (index.html) can open.
- `arcade.html` is the phone menu. Feats of Strength's host desk also sends `open` itself.
- PeerJS is used, not Cast messages, because the backup Cast launcher can't carry messages.

## How it plays
- 3 rounds (Dawn, Midday, Sunset), 6 flocks per round, unlimited shots (set SHELLS = 3 in index.html for classic 3 per flock). Everyone shoots at once; first hit takes the duck.
- Flock size grows with players (2 ducks solo, up to 4). Ducks get faster each round, and escape sooner.
- Mallard 500, Canada goose 300 (big, slow), blue-winged teal 1000 (small, zig-zags), golden duck 2500 (rare, round 2+). Round 2 pays x1.5, round 3 x2. Two ducks with one shot pays double.
- If every hunter is out of shells, the flock bails early.
- Lobby and game-over screens have practice ducks you can shoot for fun.

## Aiming (play.html)
- Uses `deviceorientation`. Builds the world direction of the phone's top edge (remote grip) and of its back (camera grip) from alpha/beta/gamma, then yaw/pitch relative to the Center pose. Tapping Center also picks the grip automatically: whichever axis is closer to level.
- Roll doesn't move the crosshair. Aim speed setting = degrees of turn from center to the TV edge (default 14, range 6 to 26).
- One Euro filter smooths jitter when still and stays quick when swinging. Aim is sent about 30 times a second.
- A shot uses the aim from 45 ms before the tap, so the thumb jolt doesn't throw it off.
- No motion data after about 2.5 s: switches to touch aiming (drag the pad, tap to fire).

## Messages
- Phone to TV: `hello {name,cid}`, `aim {x,y}` (x = ±1 at the screen edges; y uses the same scale), `bang {id,x,y}`, `center`, `start`.
- TV to phone: `state`, `shot {hit,pts,shells,double}`, `empty`, `full`.

## TV rendering (v2 graphics, Dec 19)
- 2D canvas, not three.js. Almost everything is drawn once when a round starts, then stamped each frame:
  - background: sky, hazy hills (two ridges), two rows of trees, barn and silo, water with a blurred mirror reflection of the sky and treeline, wave bands, sun glitter, vignette
  - sun rays (slowly rotating, clipped to the sky), mist band over the treeline (drifts), water ripples (scroll), two reed layers that sway in the wind, and a static bank with the French Creek Gun Club sign
  - ducks: 16 flap frames + 1 hit pose per species, drawn in "duck units" with shaded bodies, outlines, and two-part wings (the span foreshortens with the flap, the primaries fan out). Each round tints them with that time of day's light (warm from above, cool underneath).
- Scenery: distant V-flocks of geese cross the sky every 12-24 s; fireflies blink in the reeds at sunset.
- Shots: muzzle flash, small screen shake, white hit flash on the duck, smoke puff, feather burst; ducks tumble with X eyes and splash into the open water with ripple rings.
- Crosshairs draw on a separate top canvas so they show over the lobby.
- Resolution adjusts automatically on the Google TV (starts at 1.25x, drops a step if frames average over 40 ms, climbs back only under 19 ms). Only the screen canvas changes size; the scene layers and duck sprites are NOT rebuilt (that rebuild froze the game 1-2 s mid-flock, which showed as fps dipping to ~10). They're rebuilt at the new scale at the next round start. The fps readout shows at the bottom left with `?tv=1`.
- Performance (Dec 19): blurred layers (sun rays, mist, clouds) are built at 1/2 to 1/4 resolution, which cut round loading from ~1.7 s to ~0.4 s in testing with no visible change. Sounds are synthesized once into clips (OfflineAudioContext, a few takes each) and played back, instead of building a ~15-node synth per quack and per shot; live synthesis is the fallback until the clips are ready. Feathers and score pop-ups are cached images. Screen shake moves in whole pixels.
- Test hooks on `window.ducks`: `view(0|1|2)` switches the time of day, `spawn(type)` adds a practice duck, `spr` exposes the sprite frames, `sfx._clips` the pre-rendered sounds.

## Golf TV test (Dec 20)
- `golf-test/` holds a light 3D golf concept scene (three.js) to measure frame rate on the Google TV. It loops a flyover and a demo drive and shows fps (now, average, low) top left.
- To run it: open https://kcq101.github.io/DuckHunt/?golf on the phone in Chrome and tap **Cast golf TV test**. The phone sends `golftest`; the TV shows `golf-test/?tv=1` full screen over Duck Dash and pauses Duck Dash's drawing. Stop casting to end it.
- The TV page now runs a detail test: six levels (tree models, ground detail, tree count, shadows, resolution), one 14 s flyover each, then a results table (avg and low fps). `golf-test/?tv=1&loop=1` gives the old looping demo.
- Duck Dash itself is unchanged when the page is opened without `?golf`.

## Ideas not built yet
- Pump to reload (jerk the phone down), clay pigeon bonus round, a retriever dog that brings ducks back, per-flock "best shot" callouts, phone-side shot sound.
