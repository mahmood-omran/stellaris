# StellarIS

A turn-based space mission design game: pick an objective, build a spacecraft within a budget, launch it to the Moon or Mars, and read a report that explains why the mission worked or failed.

![StellarIS start screen](docs/stellaris.svg)

**Play it in the browser: [mahmood-omran.github.io/stellaris](https://mahmood-omran.github.io/stellaris/)**

## What it is

- **1 to 4 players on one device**, taking turns: each player designs a spacecraft for the same mission seed, launches it, and compares scores at the end.
- **4 objectives** with different requirements: Moon orbit, Moon landing, Mars orbit, Mars lander.
- **29 components** in six groups: 8 science instruments, 4 engines, 5 power systems, 4 antennas, 4 radiation-shielding options and 4 launch vehicles.
- **13 anomalies** spread across the cruise, arrival, landing and operations phases, each with two or three possible responses.
- **A mission seed.** The same seed gives the same anomaly rolls, so two players can compare designs and decisions on equal terms.
- **A mission report** at the end: the outcome, the score, and a check-by-check explanation of what worked and what didn't.

## How to play

1. **Crew.** Choose 1 to 4 players, give each a name, and set a mission seed.
2. **Objective.** Pick a destination. Each one has its own Δv requirement, cost cap, cruise time, operations period and science goal.

   | Objective | Δv needed | Cost cap | Cruise | Operations | Science goal |
   | --- | --- | --- | --- | --- | --- |
   | Moon orbit | 4.0 km/s | $250M | 5 days | 90 days | 50 pts |
   | Moon landing | 5.9 km/s | $400M | 5 days | 14 days | 60 pts |
   | Mars orbit | 5.7 km/s | $550M | 259 days | 120 days | 80 pts |
   | Mars lander | 4.3 km/s | $700M | 259 days | 90 days | 100 pts |

   Δv is counted from the low Earth parking orbit the launcher delivers to.
3. **Design.** Choose instruments, engine, propellant mass, power system, antenna, shielding and launcher. A live panel shows launch mass, Δv, power at the target, budget, data link, radiation dose and expected science, plus a go / no-go list of blockers and warnings.
4. **Launch.** Watch the trajectory with live telemetry: mission day, distance from Earth, one-way radio delay, propellant, power, dose and science returned. Anomalies interrupt the flight and each one needs a decision within the propellant, power, budget and risk you have left.
5. **Report.** The mission ends as a success, a partial success or a failure, with a score and an explanation of the result.

## What the game models

- **Δv** from the rocket equation, Δv = Isp·g₀·ln(m_wet / m_dry), with tanks adding 12% of the propellant mass to the dry mass.
- **Launch mass** against the chosen launcher's low Earth orbit capacity, and the launcher's own reliability.
- **Solar power** falling with 1/r² (inverse square law) as the spacecraft moves away from the Sun, plus RTG output, instrument demand and surface heaters.
- **Data rate** falling with distance squared against what the instruments actually produce, so a small antenna can throw away science.
- **Radiation dose** accumulated over cruise and operations, reduced by the shielding you chose, against the tolerance of the electronics.
- **Electric propulsion**: very high Isp, but it needs about 1.5 kW, takes months of spiralling and adds Van Allen belt dose. Ion thrusters cannot land.
- **Budget**: the design cost plus whatever the anomaly responses cost you.

## Scoring

10 points per science point, $2M for every million left unspent (only if the mission completes), a 200 point success bonus, and 5 points lost for every million over the cap. A failed mission scores zero. Finished runs go into a local leaderboard kept in the browser.

## Controls

- <kbd>Space</kbd> pause / resume
- <kbd>1</kbd>–<kbd>4</kbd> choose an anomaly response
- Manual landing: hold <kbd>Space</kbd> or <kbd>↑</kbd> to thrust, <kbd>←</kbd> <kbd>→</kbd> to steer
- Speaker button in the header: sound effects on / off

## Run it locally

Open `index.html` in any modern browser. That's it: the whole game is one self-contained file with no build step, no dependencies and no network requests.

## Project structure

```
index.html          the whole game: markup, styles, physics models and game logic
docs/stellaris.svg  screenshot of the start screen
LICENSE             MIT
```

## Notes

Part values are approximate public figures or teaching assumptions, kept in named data objects at the top of the script so they can be replaced with real mission data. This is an educational simulator, not mission analysis software.

## License

MIT, see [LICENSE](LICENSE).
