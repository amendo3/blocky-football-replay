# Blocky football replay

A lightweight 3D replay of Ole Miss at Texas, October 24, 2026 (Texas 34, Ole Miss 27). Simple box players run all 205 plays.

## Run it

Download the repo (Code, then Download ZIP), unzip it and open `index.html` in a browser. Nothing to install. It needs internet to load three.js.

It opens on the 50-yard Manning to Wingo touchdown. Use Back and Next to step through plays; it carries on to the next play by itself.

## Put it on a website

Host `index.html` and embed it:

    <iframe src="index.html" width="100%" height="600" style="border:0"></iframe>

## Use it in Unreal Engine 5

`positions-texas.json` holds every player and ball position for every play. Not yet tested in Unreal.

- Units are centimeters and the origin is midfield: X runs goal to goal, Y across the field, Z up.
- 12.5 frames per second. Each frame is `x, y` for players 0 to 21, then `x, y, z` for the ball.
- Players 0 to 10 are the offense (or kicking team), 11 to 21 the defense. `players` gives team, and number and name where known.
- `offense` and `team` are indexes into `teams`.
- Positions only: facing and animation are up to the game.

## Accuracy

Snap spots, results, most throw distances and directions, and named players come from ESPN's play-by-play through the open sportsdataverse data. Formations, routes and other player movement are estimated.

Not affiliated with ESPN, the NCAA or either school.
