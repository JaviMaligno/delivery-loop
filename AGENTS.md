# Working on delivery-loop

Guidance for agents changing the plugin itself. What the plugin does is in [README.md](README.md).

## Do not overfit the core

The core is meant to be shared; a core full of single-case rules becomes noise, and moving things on
every version breaks sessions halfway through (2026-10-21 and 2026-10-22).

- When a trial run hits a friction, write the general behaviour that explains it, not the case.
- A friction enters the core only if it is a general principle or repeats in at least two trial runs.
  If it belongs to one project, it goes to that project's profile; if it is a single case, note it and
  wait to see whether it repeats.
- Before changing something a recent version decided, justify why the previous version was wrong, not
  only why the new one is better (v0.5 moved again the task file that v0.4.2 had moved that morning).
- A user's answer to one case is not a profile rule: before routing it as durable, ask whether it holds
  for every case or only for that one (an answer was turned into a project rule without asking and the
  user withdrew it).
- Setup problems (sandbox, credentials, expired connectors, network, tools not exposed) are not plugin
  frictions to fix one by one: phase 0 surfaces them in a single round.
