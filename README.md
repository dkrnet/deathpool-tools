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

## Design boundaries

- Keep reusable code and templates here. Keep participant data and season records in each league’s repository.
- Configure the submission channel, voting rules, eligibility criteria, turn length, timeout and makeup rules, scoring, and tie-breakers per season.
- Use submission timestamps to resolve deadlines. Make updates and notices safe to retry without creating duplicate picks or messages.
- Treat automated evidence checks as preliminary. The commissioner resolves disputed eligibility, verifies death reports, and approves final standings.

## First milestone

Build the preseason and draft workflows first. Rehearse with a mock snake draft that exercises a round reversal, duplicate pick, ambiguous eligibility, and expired turn before enabling live notifications.
