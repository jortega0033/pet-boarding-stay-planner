# Pet Boarding Stay Planner

Phase 1 of [the program](https://github.com/jortega0033/pet-boarding-stay-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Check a full stay before confirming | Keep every accepted night in an allowed room | The worked calendar assigns three bookings for a score of 18 |
| Understand a booking left out | Show which input rules block its room choices in the chosen plan | Replay each reason with a separate day-by-day check |
| Review the same calendar tomorrow | Keep an immutable checked revision and export dates and reasons | The same result reopens in offline Chrome |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite saves immutable source revisions and checked results with a versioned export.

Phase 1 handles up to 24 booking requests, eight rooms and 30 local calendar nights. A stay uses one room throughout. The shop enters its own room and pair rules for fictional booking IDs.

### Core method

1. Map check-in and checkout to half-open integer-night intervals. Add separate room-specific turnaround nights after departure and remove edges touching blackout dates. Match the required features before generating options.
2. Represent nights as integer bitsets. Build assignment options for each stay. In the same room any occupied or turnaround night overlap is forbidden. Pair rules restrict simultaneous occupancy in declared neighboring rooms. Turnaround masks affect only room availability.
3. Search one choice per booking, including leaving it out. Select constrained stays first. Use an upper bound from feasible remaining options plus current score and memoize masks along with the booked IDs needed by future pair exclusions. Maximize priority points, then accepted count, then the stable sorted booking and room keys.
4. Reconstruct assignments and checked per-option conflict witnesses against the chosen plan. A nonselected request with a compatible swap can still lose on score. Report present-plan conflicts separately from that objective outcome. Independently enumerate small room assignments and replay dates without using production masks.

### Data contracts

- A booking has stable ID, arrival and departure dates, needed room tags and nonnegative priority points. The calendar declares ordered rooms, blackout ranges, adjacency and exact pair exclusions.
- A result carries selected room per booking, exact objective tuple, input hash and search completion status. Rejected room options carry related booking, room and first conflicting night when there is one.
- A cap returns unfinished with any incumbent labelled as such. It cannot replace a checked revision.

### Local workflow and failure boundaries

Open the two-room example, inspect the left-out stay and export the checked calendar. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. PB-Tiny has rooms A and B. Q scores eight and requests A only on nights 0 and 1. F scores six and can use A or B on nights 0 and 1. T scores four, uses B and overlaps nights 1 and 2. R scores four, uses B on night 2. With zero turnaround the optimum is Q in A and F then R in B for 18 points.
2. Add a one-night turnaround to B. F then R is illegal because B is held on night 2. A separate pair-rule case rejects neighboring room occupancy on exactly night 1 and permits the same rooms on adjacent half-open intervals.
3. PB-Large repeats the four worked requests six times, at offsets 0, 5, 10, 15, 20 and 25. Each block has disjoint nights and the same two allowed rooms. Add six rooms whose tags are not eligible. The optimum is 108 points with 18 accepted bookings.

Match exact score and accepted count on 280 exhaustive small calendars. The four-request demo gets 18 points from three stays.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/pet-boarding-stay-planner/issues/1) lists the finish line. Estimated effort is 82 engineer hours.

1. Match exact score and accepted count on 280 exhaustive small calendars. The four-request demo gets 18 points from three stays.
2. Verify the chosen plan and each returned room conflict independently. Finish the pinned 24-request calendar at 108 points within 45 seconds on the recorded CPU.
3. Save the worked plan in offline Chrome, restart and export the same calendar and conflict details.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 PB-01 Define local stays, room rules and dates | The current scaffold | 13 |
| 2 | #3 PB-02 Build stay options and occupancy masks | #2 PB-01 | 14 |
| 3 | #4 PB-03 Find exact booking assignments | #3 PB-02 | 16 |
| 4 | #5 PB-04 Compare with exhaustive calendars | #2 PB-01 | 14 |
| 5 | #6 PB-05 Build room calendar and booking review | #4 PB-03, #5 PB-04 | 13 |
| 6 | #7 PB-06 Save and replay checked calendars | #5 PB-04, #6 PB-05 | 12 |

PB-02 and PB-04 both start from PB-01. The solver uses PB-02 and its output is checked by PB-04 before the browser work.
