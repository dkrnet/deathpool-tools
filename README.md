# Death Pool Tools

Reusable tools and templates for running a celebrity death pool in GitHub. The first planned deployment is for the 2028 season.

## Season workflow

| Phase | Planned support |
|---|---|
| Preseason | Publish proposed rules, accept change proposals, run a vote, and publish the approved rules and vote outcome. |
| Draft | Publish the snake order, current turn, deadlines, and each accepted pick’s player, position, and celebrity. Check turn order, duplicate selections, slot availability, and Wikipedia evidence. Route ambiguous cases to the commissioner. |
| Turn notices | Notify the next player when their turn starts, with the exact deadline. On expiry, check for a timely submission, then notify the skipped player and the next player. |
| Season monitoring | Periodically check public sources for death reports and accept evidence from players. Record dates and links for commissioner review. |
| Season close | Calculate provisional standings using approved records and season rules. Let the commissioner review and publish final scores and tie-break results. |

## Picks awaiting a ruling

- Keep the current turn clock running when a complete, timely pick requires a human ruling. If the deadline arrives while the ruling is pending, provisionally accept the pick, show that status on the board, and advance the draft with the next player's window starting at the deadline.
- Preserve the submission timestamp and the provisional acceptance timestamp. If the pick is later upheld, retain its original selection time. If it is ruled invalid, apply the season's replacement rules and preserve subsequent valid picks.

## Selection challenges

- Let an authenticated player flag a specific pick, state the reason, and optionally attach a rule citation or evidence links. Record the submission time and notify the assigned reviewer and the player whose pick was challenged.
- Track challenges as pending or resolved. A flag opens a review. Apply the approved season rules to draft timing, pick status, and any replacement while a challenge is pending or after it is upheld.
- The commissioner normally rules on the challenge and records the decision, rationale, and any resulting roster correction. Preserve the original selection and the ruling in the audit history.
- For challenges involving a conflict of interest for the commissioner, including challenges to their own picks, route the case to a designated alternate commissioner. The alternate must be a different person, must not be a player in the active season, and must have no conflict in the case.
- Enforce the non-player requirement against the active season roster when assigning the alternate, when roster membership changes, and before accepting a ruling. Use verified account identities for the comparison. If no eligible alternate is available, leave the challenge pending for the league's approved fallback.

## Design boundaries

- Keep reusable code and templates here. Keep participant data and season records in each league’s repository.
- Configure the submission channel, voting rules, eligibility criteria, turn length, timeout and makeup rules, scoring, and tie-breakers per season.
- Use submission timestamps to resolve deadlines. Make updates and notices safe to retry without creating duplicate picks or messages.
- Treat automated evidence checks as preliminary. The commissioner resolves disputed eligibility, verifies death reports, and approves final standings.

## Draft sequencing and deadline settings

Make the sequencing method and each deadline independently configurable per season. Ship these defaults from the 2028 draft rules.

| Setting | Default |
|---|---|
| Draft sequencing | Snake |
| Opening order | Randomized after signups close |
| Selection window | 12 hours per turn |
| Draft-start notice | At least 24 hours before the draft |
| Missed-pick makeup window | 48 hours after the regular draft ends |
| Deferred replacement window | 48 hours after the later of regular draft completion or official invalidation notice |
| Category challenge window | 48 hours after selection or category reassignment |
| Preseason amendment voting and fallback conflict voting | 48 hours from official notification |
| Amendment and authoritative rules deadline | No later than 24 hours before the draft starts |
| Notice before resuming after a channel outage | At least 2 hours |
| Post-season verification | 10 calendar days after the season ends, in the league time zone |

Support three sequencing methods. For an opening order of A–B–C–D, the first four rounds are:

| Method | Round 1 | Round 2 | Round 3 | Round 4 |
|---|---|---|---|---|
| Snake | ABCD | DCBA | ABCD | DCBA |
| Linear | ABCD | ABCD | ABCD | ABCD |
| Third-round reversal | ABCD | DCBA | DCBA | ABCD |

Third-round reversal continues alternating after Round 3. Allow the league to randomize the opening order or use a commissioner-supplied order with each active player represented exactly once. Validate and record the opening order before generating the pick sequence. Use the same turn clock, pick validation, and notifications for all three methods. Defer auction and salary-cap formats to a separate workflow.

Calculate deadlines from the triggering event and the season's approved configuration. Keep timing behavior, such as provisional acceptance at turn expiry and immediate replacements bounded by the next turn, separate from the sequencing method. Validate and snapshot the approved settings before the draft. Prevent routine configuration edits from altering live deadlines or order.

## First milestone

Build the preseason and draft workflows first. Rehearse with a mock snake draft that exercises a round reversal, duplicate pick, ambiguous eligibility, an expired turn, challenges to both a player's and the commissioner's picks, and rejection of a ruling from an alternate who is on the active roster before enabling live notifications.
