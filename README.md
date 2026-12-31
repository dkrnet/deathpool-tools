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

## Selection challenges

- Let an authenticated player flag a specific pick, state the reason, and optionally attach a rule citation or evidence links. Record the submission time and notify the assigned reviewer and the player whose pick was challenged.
- Track challenges as pending or resolved. A flag opens a review. Apply the approved season rules to draft timing, pick status, and any replacement while a challenge is pending or after it is upheld.
- The commissioner normally rules on the challenge and records the decision, rationale, and any resulting roster correction. Preserve the original selection and the ruling in the audit history.
- Proposed recusal policy for league approval: when the challenged pick belongs to the commissioner, route the case to a rules-designated alternate with no conflict. If no eligible alternate is available, keep the case pending and use the league's approved fallback. Enforce the assignment so the commissioner cannot rule on their own pick.

## Design boundaries

- Keep reusable code and templates here. Keep participant data and season records in each league’s repository.
- Configure the submission channel, voting rules, eligibility criteria, turn length, timeout and makeup rules, scoring, and tie-breakers per season.
- Use submission timestamps to resolve deadlines. Make updates and notices safe to retry without creating duplicate picks or messages.
- Treat automated evidence checks as preliminary. The commissioner resolves disputed eligibility, verifies death reports, and approves final standings.

## First milestone

Build the preseason and draft workflows first. Rehearse with a mock snake draft that exercises a round reversal, duplicate pick, ambiguous eligibility, an expired turn, and challenges to both a player's and the commissioner's picks before enabling live notifications.
