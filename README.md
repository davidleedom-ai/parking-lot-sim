# Parking Lot Simulator

Self-driving cars arrive at a store parking lot, find the open spot closest to the door, park, and leave again without hitting each other.

Live demo: https://davidleedom-ai.github.io/parking-lot-sim/

## How it works

- **Choosing a spot:** each arriving car reserves the best open spot, so two cars never head for the same one. "Closest to the store" minimizes walking distance; "First open spot" minimizes driving.
- **Switching:** if a better spot opens up while a car is still on its way and can still reach it, the car switches.
- **Driving:** aisles are one-way. Each car follows a planned route and brakes for any car in its path.
- **Backing out and merging:** before backing out or pulling onto the top road, a car checks for a gap and claims the space it needs. Other cars wait until it is clear.
- A collision counter checks every pair of cars each frame. It should stay at zero.

## Running locally

No build step. Open `index.html` in a browser.

## License

MIT
