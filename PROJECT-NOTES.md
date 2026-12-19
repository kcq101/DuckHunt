# GrindTime Ducks: project notes

Duck hunting for the TV. The phone is the gun: you aim by pointing it, Wii-zapper style. Built by Kevin with Claude, Dec 2026. A sibling of GrindTime Bowling (same pairing and Cast setup).

## Links
- **Game (TV screen):** https://kcq101.github.io/DuckHunt/
- **Phone gun:** https://kcq101.github.io/DuckHunt/play.html?r=CODE (the QR code on the TV fills in the code)
- **TV receiver (Google Cast):** https://kcq101.github.io/DuckHunt/?tv=1
- **Repo:** https://github.com/kcq101/DuckHunt (GitHub Pages from `main`, root folder)

## Google Cast
- Needs its own Custom Receiver app in cast.google.com/publish (no new $5 fee). Receiver URL: `https://kcq101.github.io/DuckHunt/?tv=1`. Publish it, then paste the Application ID into `CAST_APP_ID` near the top of the script in `index.html`. The Cast button stays hidden until that's set.
- Saving in the console didn't work in the phone layout for bowling; use Desktop site mode or a computer.
- Message namespace: `urn:x-cast:com.grindtime.ducks`. PeerJS peer id: `gtducks-<code>`.

## How it plays
- 3 rounds (Dawn, Midday, Sunset), 6 flocks per round, 3 shells per hunter per flock. Everyone shoots at once; first hit takes the duck.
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

## TV rendering
- 2D canvas, not three.js: sky, hills, treeline, barn, and water are drawn once into a background layer; reeds and the Gun Club sign go into a foreground layer that ducks fly out from behind. Crosshairs draw on a separate top canvas so they show over the lobby.
- Resolution adjusts automatically on the Google TV (starts at 1.25x, drops if frames run over 40 ms). The fps readout shows at the bottom left with `?tv=1`.

## Ideas not built yet
- Pump to reload (jerk the phone down), clay pigeon bonus round, a retriever dog that brings ducks back, per-flock "best shot" callouts, phone-side shot sound.
