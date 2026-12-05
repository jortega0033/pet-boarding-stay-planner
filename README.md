# Pet Boarding Stay Planner

Room assignment for independent boarding shops. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8877/ in Chrome.

    python -m pet_boarding_stay_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a checked room-assignment planner, then extend it with connected rooms, transfers, rolling changes and handover reports.

**Score.** Count incorrect optima, invalid room assignments and wrong rejection witnesses against independent checks. Target zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find and verify the best legal boarding assignments. Match exact score and accepted count on 280 exhaustive small calendars. The four-request demo gets 18 points from three stays. | 82 | [#1](https://github.com/jortega0033/pet-boarding-stay-planner/issues/1) |
| 2 | Connected room choices. Seventy paired-room cases preserve shared nights. | 88 | [#9](https://github.com/jortega0033/pet-boarding-stay-planner/issues/9) |
| 3 | Room transfers during stays. Sixty tiny calendars match the minimum transfer count. | 90 | [#10](https://github.com/jortega0033/pet-boarding-stay-planner/issues/10) |
| 4 | Rolling arrivals and locked bookings. Eighty reruns keep all locked assignments and report edits. | 88 | [#11](https://github.com/jortega0033/pet-boarding-stay-planner/issues/11) |
| 5 | Longer calendar search. Fifty stored schedules keep stable objectives when extended. | 92 | [#12](https://github.com/jortega0033/pet-boarding-stay-planner/issues/12) |
| 6 | Portable boarding handovers. Thirty shift bundles replay room ranges and explanations offline. | 87 | [#13](https://github.com/jortega0033/pet-boarding-stay-planner/issues/13) |

Phase 1 is estimated at 82 engineer hours. The full program is estimated at 527 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/pet-boarding-stay-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
