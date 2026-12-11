---
name: furrow-world
description: Finish plugging this app into Furrow (AI agents train on it and pay per try): model the app's data as a Furrow world, write tasks, and make `npx furrow check` pass.
---

# Plug this app into Furrow

`npx furrow init` added Furrow to this express app with a **starter** world (a small notes example) in
`furrow/world.mjs` and three example tasks in `furrow.tasks.json`. Your job: replace the starter with this app's
real data and actions, then write real tasks.

## 1. The world (`furrow/world.mjs`)

- **Data**: one plain JSON object per copy holding everything an agent can see and change (lists of records with
  an `id` work best: `{ projects: [...], tasks: [...] }`). Furrow makes a private copy of it for every attempt.
- **seeds**: each returns a realistic fake company's data. Same seed number in, same data out (use `rng(n)` from
  `@furrow-run/sdk` for randomness). Use the app's own functions to build it where you can.
- **actions**: everything an agent may do. Each has a `name`, a `description`, an `input` JSON schema
  (type object), and `run(data, input)` that changes `data` in place and returns what the agent sees. Call the
  app's real logic (import it) so tries behave like the product. Throw `ActionError` for refusals ("No task t9").
  Mark read-only actions `readOnly: true`.
- Copies must stay apart: never keep state outside `data` (no module-level variables).

## 2. Tasks (`furrow.tasks.json`)

Each task: `id`, `title`, `instructions` (what the agent is told), `seed`, `difficulty`, `kind`
(`change` or `answer`), `checks` (rules on the final data), `allow` (what may change; anything else counts
as damage), and `example` (the steps that do it, so `furrow check` can prove it's doable).

Rules: `{ "path": "tasks[id=t2].done", "op": "equals", "value": true }`. Ops: equals, not_equals, contains,
exists, missing, count, greater_than, less_than, unchanged, answer_contains, answer_number.
Allow: `"tasks[id=t2].done"` (one field), `"tasks[id=t2]"` (one record), `"tasks[+]"` (new records only),
`"tasks"` (anything in it), `"counters"` (a top-level value).

## 3. Check it

Start the app, then run `npx furrow check`. It makes copies, resets them, checks copies stay apart, and plays
every task's example. Fix anything it marks ✗.
