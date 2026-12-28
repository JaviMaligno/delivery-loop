# Phase 9 — close

in: verified merge, or hand-off from phase 8 per `tracker.done-on-handoff`.
out: tracker → `state-done` with evidence links · evidence linked in PR + ticket · merged branches deleted (remote+local) or kept with the reason · workspaces removed · test data cleaned · report.
done-when: tracker state + git state match the report; no ID without evidence; no 🔄 open; test data cleaned or recorded as not reversible.

behaviours:
- an ID still 🔄 → no close: tracker stays at `state-review`, the ticket gets what is pending and its wait; resuming at the wait's deadline re-enters phase 7 for those IDs only.
- evidence (visual where possible) + regression proof are part of the close, not optional.
- report separates "requested works" (per ID, evidence) from "rest still works" (CI on last commit, neighbour smoke, baseline compare).
- merged branch → delete it now, remote and local. Keep it only if work continues on it, the user decided to keep that branch, or it is long-lived (integration, production, any branch other work merges into); the report names each one kept and why. Base of another open PR → retarget that PR first, then delete.
- delete a squash-merged branch: local git cannot see it as merged → confirm the PR state is merged at the host, then force-delete local; never force-delete on git's word alone.
- remove workspaces with the VCS's safe remove (it refuses uncommitted changes); never force. The delivery dir is outside them and stays.
- evidence linked from the ticket and PR (attach the captures the ticket needs: the delivery dir is local to this machine).
- `pending cleanup` lines in the task file: none left, or each written in the ticket.
- final tracker state differs from the one planned in phase 0 → only under rule `transversal/[decision-change]`, and the report says so.
- unbacked branches or leftover WIP → say so.
- durable learnings from escalations → profile at their level.

capabilities: tracker, vcs, channels.
absent: tracker none → evidence linked in PR only, say so.
size-variants: none.
skip-when: never.
