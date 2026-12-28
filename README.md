# Windward

A 3D flight simulator in one HTML file. Fly a propeller plane over a mountainous island with two airfields.

Download `index.html` and open it in a modern browser with WebGL 2. There is nothing to install, and it works offline.

## Modes

- **Take off:** start on the runway
- **Start in the air:** free flight at 4,000 ft
- **Land the plane:** start about three miles out on final approach
- **Ring course:** fly through ten rings against the clock

## Controls

| Key | Action |
| --- | --- |
| ↓ ↑ or S W | Nose up, nose down |
| ← → or A D | Roll, or steer on the ground |
| Q E | Rudder |
| R F | Power up, down |
| V | Flaps |
| G | Landing gear |
| Space | Wheel brakes |
| C | Change view (drag to look around) |
| T | Restart |
| P | Pause |
| Esc | Menu |

Touch screens get an on-screen stick and power slider. Gamepad support is included but has not been tested yet.

To take off, hold R for full power, then hold ↓ at 70 knots.

## How it looks the way it does

- **Terrain:** derivative-damped noise plus an erosion noise that carves branching gullies downhill
- **Materials:** physically based shading (GGX) for the terrain, sea and aircraft
- **Ocean:** Gerstner waves, sun glitter, clear shallows and shoreline foam
- **Sky:** ray-marched Rayleigh, Mie and ozone scattering
- **Clouds:** ray-marched 3D noise with shadows on the ground
- **Post-processing:** motion blur, bloom, tone mapping and three colour grades

Time of day, cloud cover, wave height, motion blur, colour grade and graphics quality are in Settings. If it runs slowly, set graphics quality to Low.

## Credits

Built with [three.js](https://threejs.org) r160 (MIT licence), which is included in `index.html`.
