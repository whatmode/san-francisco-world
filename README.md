# San Francisco World — first-person walking prototype

A mobile-first browser walking prototype for downtown San Francisco.

## Run it

Open `index.html` from a static web host. No build step, API key, paid map account, or backend is required. The Three.js module is loaded from jsDelivr.

For local testing, use any static file server (opening the file directly may block module loading).

## Controls

- Left thumb: move forward/back and strafe.
- Drag on the right side: look around.
- Tap **Enter the city** to start.

## Map data and limitations

- Building footprints and street geometry are requested from the public OpenStreetMap Overpass service at runtime.
- The app uses real mapped downtown geometry, with simple extruded building masses; it is not photogrammetry or detailed facade reconstruction.
- A free public Overpass endpoint is used, so an internet connection is needed and availability/rate limits are outside this project's control.
- The day/night clock is currently a simulated in-game clock.
- This is an early prototype: pedestrian/vehicle simulation, detailed storefronts, terrain-grade hills, collision/navigation, audio, and saved settings are not implemented yet.
- Mobile WebGL performance and touch behavior should be tested on the target phone.

## Credits

- Map data: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright
- 3D renderer: Three.js, https://threejs.org/
