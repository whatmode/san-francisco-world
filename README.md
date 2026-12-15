# San Francisco World — first-person walking prototype

A mobile-first, browser-based first-person walk around downtown San Francisco.

## Run it

The project is a static web app. Enable GitHub Pages in **Settings → Pages** and deploy from the `main` branch / root, or serve the repository root with any static web server. No build step, API key, paid map account, or backend is required.

Three.js is loaded as an ES module from jsDelivr, so the browser needs internet access. The city geometry is loaded at runtime from public OpenStreetMap Overpass endpoints.

## Touch controls

- Left thumb joystick: walk forward/back and strafe.
- Drag on the right half of the screen: look around.
- WALK / BRISK / JOG button: change movement speed.

## Current prototype features

- First-person camera with mobile touch controls.
- OpenStreetMap building footprints and street geometry for downtown San Francisco.
- Extruded 3D building masses, mapped road ribbons, sidewalks, and simple street dressing.
- Lightweight moving traffic and animated pedestrian figures.
- Basic building-boundary collision.
- Accelerated in-game day/night lighting and clock.

## Data, attribution, and limitations

- Map data © OpenStreetMap contributors: https://www.openstreetmap.org/copyright
- Map geometry is requested from public Overpass API instances. These are community services with rate limits and no uptime guarantee; a first load requires internet access.
- Buildings are generated from mapped footprints and height/level tags, with estimated heights where tags are absent. This is not photogrammetry and does not reproduce detailed real-world facades.
- Traffic and pedestrian figures are ambient prototype agents, not a full traffic or pedestrian simulation.
- Terrain elevation, realistic San Francisco hills, business interiors, detailed storefronts, vehicle routing/traffic lights, audio, save/load, and robust polygon collision are not implemented yet.
- Test on the target mobile browser; performance varies by device and map-service availability.

## Credits

- OpenStreetMap contributors — map data.
- Three.js — 3D rendering library: https://threejs.org/
