# AwawX envelope simulator

A single-page, browser-based simulation of a generic vehicle collision avoidance concept for mixed autonomous and manned mining fleets. Open `index.html` in any modern browser; there is no build step and no server.

Unofficial and illustrative. The map, vehicles and every parameter are placeholders, not real site data.

## The idea

Each vehicle broadcasts its position, speed and braking capability. Every 100 ms each vehicle builds a worst-case stopping corridor for itself and for its neighbours, using guaranteed minimum braking, response time, downhill grade and the age of the last message received. Two layers act on those corridors:

- **Regulatory layer** (normal running): crossing reservations with right of way, following distance, a speed governor that keeps every corridor clear, and a stopping-distance cap. In normal running the safety layer should never trip.
- **Safety layer** (envelope supervisor): if a corridor still overlaps another vehicle's, a barrier or an obstacle, the vehicle brakes. Braking can be limited to conflicts inside a forward cone around the direction of travel.

## What you can do

- Presets that reproduce common design flaws: 1 s horizon, optimistic braking, give-way-only braking, no intent sharing, bad radio, no staleness margin, safety layer only.
- Inject a regulatory fault or a radio blackout on a selected vehicle.
- Rain, with a switch for whether the system knows the road is wet.
- Draw barriers that no vehicle can cross and that stopping corridors end at.
- Add or remove vehicles with right-click or long-press; park light vehicles on the verge.
- Trucks reverse into digger, crusher and ROM pad bays to load and tip.
- Adjust the forward braking cone, right-of-way order, site speed limit, broadcast rate, packet loss, GNSS protection level and road condition.
- Zoom, pan and run at up to 10x speed.

## Hosting

The page is self-contained. It can be served from GitHub Pages, Vercel or any static host as `index.html`.
