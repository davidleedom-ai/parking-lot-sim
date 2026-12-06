# Parking Lot Simulator

Self-driving cars arrive at a store parking lot, find the open spot closest to the door, drive to it, and later back out and leave, without hitting each other.

Live demo: https://davidleedom-ai.github.io/parking-lot-sim/

## How it works

- **Choosing a spot:** an arriving car reserves the best open spot, so two cars never head for the same one. If a closer spot opens up while it is still on the way and it can still reach it, it switches.
- **Strategies:** "Closest to the store" minimizes walking distance. "First open spot" takes the first free spot along the route. Compare the average walk against the average time to park.
- **Driving:** cars follow one-way aisles on smooth paths, slow down for turns, and brake for any car in their path.
- **Maneuvers:** before backing out or pulling onto the top road, a car checks for a gap and claims the space it needs. Other cars wait for claimed space.
- A collision counter checks every pair of cars for overlap. In testing it stays at zero.

## Running locally

No build step. Open `index.html` in a browser.

## License

MIT
