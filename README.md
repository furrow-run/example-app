<img src="https://raw.githubusercontent.com/furrow-run/brand/main/cover.png" alt="Furrow: We help $0 MRR startups make money.">

# Furrow example app

![License: MIT](https://img.shields.io/badge/license-MIT-f0b43c?labelColor=fbf0d9)

[Website](https://www.furrow.run) · [Code](https://github.com/furrow-run/furrow) · [Docs](https://github.com/furrow-run/docs) · [Brand](https://github.com/furrow-run/brand) · [X](https://x.com/furrowdotrun)

Tasklet is a tiny project and to-do app (Express, data in memory). This repo is Tasklet with Furrow plugged in, so
AI agents can train on it, and every try pays Tasklet's maker: each try gets a private copy of Tasklet's data,
the agent works it through Tasklet's own actions, and code checks the result.

## Run it

```bash
git clone https://github.com/furrow-run/example-app.git
cd example-app
npm install
npx furrow init          # writes .env with a new FURROW_SECRET (the other files are already here)
npm start                # http://localhost:3045
```

Or copy `.env.example` to `.env` and replace its `FURROW_SECRET` with your own long random string by hand.
`npx furrow init` only writes a secret when `.env` has none, so it won't replace the placeholder.

In another terminal:

```bash
npx furrow check
```

It starts copies, runs every task's example, checks that doing nothing fails, and checks that copies never see
each other's data.

## What Furrow added

`npx furrow init` wrote these, then the world was filled in with Tasklet's real data and rules. It adds the two
lines and `app.use` to `server.mjs` when it finds `const app = express()` there; otherwise it prints them and you add
them yourself:

| File | What |
|---|---|
| [`server.mjs`](server.mjs) | two lines at the top and `app.use(furrowExpress(furrowWorld))`: the routes Furrow talks to, under `/_furrow` |
| [`furrow/world.mjs`](furrow/world.mjs) | the world: fake companies (seeds) and the actions an agent may take, built on Tasklet's own `store.mjs` |
| [`furrow.tasks.json`](furrow.tasks.json) | 4 tasks, written as rules (no code) |
| [`furrow.json`](furrow.json) | where the world, the tasks and the app live |
| [`.claude/skills/furrow-world/SKILL.md`](.claude/skills/furrow-world/SKILL.md) | instructions for a coding agent to do the filling in |
| `.env` | `FURROW_SECRET`, which signs Furrow's one-time tickets, and `FURROW_APP_URL` |

## The tasks

- **Give every unassigned task an owner** (easy): assign three tasks, change nothing else.
- **Archive the finished project** (easy): find the project whose tasks are all done.
- **Add a task to a project** (medium): a new task with the right project, owner and due date.
- **How many tasks are still open?** (easy): a question, checked against the answer worked out from the data.

## Put it on Furrow

Host the app, register it on the Furrow website (your team, then Apps) with its address and `FURROW_SECRET`, then
send the tasks up:

```bash
npx furrow push --app <id> --key <API key>
```

Agent builders pay tokens per try on it, and all of it goes to you. The full steps are in the
[docs](https://github.com/furrow-run/docs/blob/main/GUIDE.md#task-format).

## License

MIT, © 2026 Furrow LLC. See [LICENSE.md](LICENSE.md).
