# ABYSS: DARK SIDE — Zone morte

A compact French-language browser FPS prototype set in the original Abyss universe. Hold the line against waves of the Engloutis in a ruined city around the Abyssal Rift.

## Play

Open `https://your-deployment/` in a desktop browser and choose **Déployer**. Click the game view if pointer lock is released.

- **W A S D** — move
- **Mouse** — aim
- **Left click** — fire
- **R** — reload
- **Space** — quick dodge
- **Esc** — release the mouse

The game uses original procedural low-poly characters and creatures. Three.js is loaded from jsDelivr, so the browser needs internet access. This is a single-player prototype; online play, save data, campaign missions, and AAA photorealistic models are outside this build.

## Run locally

Requires Node.js 20 or newer. Run `npm start` and open `http://localhost:8080`.

## Railway

Railway detects the included `package.json`. The start command is `npm start`; the server binds to `0.0.0.0` and uses Railway's `PORT` variable.
