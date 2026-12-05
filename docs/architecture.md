# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `pet_boarding_stay_planner/server.py` | PB-01 | Loopback entry point and static resource allowlist. |
| `pet_boarding_stay_planner/contracts.py` | PB-01 | Define local stays, room rules and dates. |
| `pet_boarding_stay_planner/options.py` | PB-02 | Build stay options and occupancy masks. |
| `pet_boarding_stay_planner/search.py` | PB-03 | Find exact booking assignments. |
| `pet_boarding_stay_planner/reference.py` | PB-04 | Compare with exhaustive calendars. |
| `pet_boarding_stay_planner/browser.py` | PB-05 | Build room calendar and booking review. |
| `pet_boarding_stay_planner/verification.py` | PB-06 | Save and replay checked calendars. |

The reference reconstructs nights directly from source dates. The UI displays only results that the checked replay can reproduce.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
