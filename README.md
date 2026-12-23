<p align="center">
  <img src="https://avatars.githubusercontent.com/u/42077334?s=200&v=4" alt="Vulkano Logo" width="100">
</p>

<h1 align="center">🌋 Vulkano Framework — AI Harness</h1>

<p align="center">
  <strong>The full-stack framework your AI agent already knows how to drive.</strong><br>
  Express MVC backend + Vue 3 frontend, bundled by Vite — shipped with the rules, skills, hooks and tests that keep AI-written code on convention.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI--ready-Claude%20Code-ff5722?style=for-the-badge" alt="AI-ready">
  <img src="https://img.shields.io/badge/Node-%3E%3D26-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node >=26">
  <img src="https://img.shields.io/badge/Vue-3-42b883?style=for-the-badge&logo=vue.js&logoColor=white" alt="Vue 3">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
</p>

<p align="center">
  <a href="https://opencollective.com/vulkanojs#backer"><img src="https://opencollective.com/vulkanojs/backers/badge.svg" alt="Backers"></a>
  <a href="https://opencollective.com/vulkanojs#sponsor"><img src="https://opencollective.com/vulkanojs/sponsors/badge.svg" alt="Sponsors"></a>
  <a href="https://scrutinizer-ci.com/g/vulkanojs/vulkano/?branch=master"><img src="https://scrutinizer-ci.com/g/vulkanojs/vulkano/badges/quality-score.png?b=master" alt="Scrutinizer Code Quality"></a>
</p>

---

## What is Vulkano?

Vulkano is a full-stack framework that gives you a convention-based Express API backend ([`@vulkano/core`](https://github.com/vulkanojs/vulkano-core)) and a Vue 3 frontend — both running from the same project, bundled by Vite.

Inspired by [KumbiaPHP](https://www.kumbiaphp.com).

---

## Why an AI Harness?

AI agents write code fast. Left alone, they also guess where files go, reinvent patterns, and drift from conventions. Vulkano ships the harness that keeps them on rails:

- **Rules, not guesswork** — [`AGENTS.md`](AGENTS.md) routes the agent to the right doc in [`references/AGENTS/`](references/AGENTS/) for the area it touches: architecture, backend, frontend, build, workflow.
- **Skills with worked code** — `.claude/skills/vulkano-skills/` holds ready-made patterns (controllers, models, auth, views, components, forms, stores, testing) that load automatically when a task matches.
- **Instant feedback** — a `PostToolUse` hook runs `vp check` on every file the agent edits ([`scripts/agent-check.js`](scripts/agent-check.js)), so lint and type errors surface immediately.
- **Conventions enforced by tests** — [`test/conventions.test.js`](test/conventions.test.js) fails the build when layers, entrypoints, naming or mirrored tests break the rules.
- **A reviewer that knows the rules** — the `vulkano-reviewer` subagent checks diffs against `references/AGENTS/` for what lint, types and tests can't judge.
- **Project memory that survives updates** — [`PROJECT.md`](PROJECT.md) holds your project's decisions; template updates never touch it.

The result: you describe the feature, the agent builds it the Vulkano way.

---

## Project structure

- `app/` is the backend
- `frontend/` — multi entry point for Vue 3 SPA or vanilla JS

See [references/AGENTS/BUILD.md](references/AGENTS/BUILD.md) for how multiple entry points work.

Full folder layout: see **[references/AGENTS/ARCHITECTURE.md](references/AGENTS/ARCHITECTURE.md)**. Rules per area: `references/AGENTS/BACKEND.md` and `references/AGENTS/FRONTEND.md`. Worked code (routing, controller/model, auth, components, forms, testing, ...) lives as Claude Code skills under **`.claude/skills/`**, loaded automatically when a task matches.

---

## Stack

| Layer     | Technology                                               |
| --------- | -------------------------------------------------------- |
| Runtime   | Node.js >=26, pnpm                                       |
| Backend   | Express 5, Mongoose, Socket.io, JWT, i18n, @vulkano/core |
| Frontend  | Vue 3, Vue Router, JS Vanilla, Vite                      |
| Styling   | SCSS, Foundation Sites                                   |
| Dev tools | Nodemon, Vite Plus                                       |

---

## Before you start

Make sure you have these installed on your machine:

- **nvm** (recommended, manages Node versions) — [github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm):

  ```bash
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
  source ~/.bashrc
  nvm install 24
  nvm use 24
  ```

- **pnpm** — run this once in your terminal:

  ```bash
  # macOS / Linux
  wget -qO- https://get.pnpm.io/install.sh | sh -

  # Windows
  iwr https://get.pnpm.io/install.ps1 -useb | iex
  ```

- **Vite+** (`vp` CLI — installs Vite, Vitest, and the rest of the toolchain globally):

  ```bash
  # macOS / Linux
  curl -fsSL https://vite.plus | bash

  # Windows
  irm https://vite.plus/ps1 | iex
  ```

  Then open a new terminal and verify it works: `vp help`

- **MongoDB** (optional — only needed if you use models)
- **Redis** (optional — Socket.io adapter or sessions)

---

## Installation

`.claude/skills/vulkano-skills` is a git submodule — plain `git clone` leaves it empty. `vp install`'s `postinstall` hook runs `git submodule update --init --recursive` automatically, so a normal clone + install is enough. If it's still empty (e.g. installed from a tarball with no `.git`, or `.gitmodules` missing/broken):

```bash
git submodule update --init --recursive
# still empty?
git clone https://github.com/vulkanojs/vulkano-skills.git .claude/skills/vulkano-skills
```

```bash
vp install
```

**New project?** Run the interactive cleanup — choose how many frontend entrypoints you want (1 keeps only `website`, 2 keeps both as shipped) and optionally strip the demo boilerplate (example controller/model, `HelloWorld` component, demo view):

```bash
vp run clean
```

Asks for confirmation before deleting anything. Skip this if you want to keep both entrypoints and the demo as a reference.

---

## Dev workflow

| Command        | Description                                                      |
| -------------- | ---------------------------------------------------------------- |
| `vp run dev`   | Start Express + Vite dev server with HMR                         |
| `vp run clean` | Choose entrypoint count + remove demo boilerplate (new projects) |
| `vp build`     | Build frontend assets into `public/`                             |
| `vp run start` | Start Express in production mode                                 |
| `vp lint`      | Format/lint/typecheck                                            |
| `vp test`      | Run tests                                                        |

`vp run dev` starts Express and the Vite dev server together, but **only one port matters**: open `http://localhost:$PORT` (`8000` by default, set in `.env`). Express serves the page and injects the Vite-bundled frontend automatically — no need to also open `localhost:5173` in a second tab, that's Vite's internal dev server, not a second app.

---

## Environment variables

Copy [`.env.example`](.env.example) to `.env` in the project root and adjust the values. Every variable is documented there.

---

## Working with your AI agent

Be specific about the layer, the data, and the behavior you want.

Instead of: _"add a contact form"_
Say: _"add a contact form with name, email, and message fields, a
`ContactController` that validates them and saves a `Contact` model, and a success message on the frontend"_

Instead of: _"add authentication"_
Say: _"add JWT login using the existing `@vulkano/core` auth conventions, with a `User` model and a login view under `frontend/website/views/Login`"_

Instead of: _"show a list of users"_
Say: _"add a `/users` route backed by `UserController#index` that returns paginated `User` documents, and a `frontend/website/views/Users/Index.vue` that renders them in a table"_

Claude Code picks up the controller/model/view/auth/testing conventions
automatically from `.claude/skills/` — no need to paste them into your
prompt. See [AGENTS.md](AGENTS.md) for the rules your agent reads
automatically (Claude Code, and any tool that honors
`AGENTS.md`/`CLAUDE.md`) — workflow, security boundaries, and handoff
checklist.

### Common tasks

#### Add a new table/collection

1. Tell your AI agent: _"add a `[table]` model with fields `[...]`"_
2. The agent will create/update `app/models/[table].js`

#### Save data through the API

1. Tell your AI agent: _"add a route to save `[table]` to the database"_ — usually `domain.com/api/[table]`
2. The agent creates the matching controller under `app/controllers/api/` and wires it to the model

#### Show records — frontend view or backend view

Say which one you want, they're not the same:

- **Frontend view** (Vue SPA, client-rendered): _"create a view to show `[table]` records"_ → `frontend/website/views/[Table]/Index.vue`, fetches data via `frontend/website/Api.js`
- **Backend view** (Nunjucks, server-rendered): _"create a backend view to show `[table]` records"_ → `app/views/[table]/index.html`, rendered by the controller via `res.vsr`/`res.render`

#### Add a form

1. Tell your AI agent: _"create a route to create a form"_ (e.g. _"add a `/posts/new` route with a form to create a `Post`"_)
2. The agent adds the route in `frontend/website/routes.js` and a view under `frontend/website/views/`, wired to the API route that saves the model

| Task          | What to tell your agent                                                  |
| ------------- | ------------------------------------------------------------------------ |
| New component | _"add a `PostCard` component"_ → `frontend/website/components/PostCard/` |
| Run checks    | `vp check` (format/lint/typecheck) and `vp test` (tests)                 |

### Image optimization

Drop photographic images (`.jpg`/`.jpeg`/`.png`) directly under `public/img/`, then run:

```bash
vp run webp
```

Details (what the script rewrites, `loading="lazy"` on `<img>`): see **[references/AGENTS/FRONTEND.md § Assets](references/AGENTS/FRONTEND.md#assets)**.

---

## Deployment

The framework supports several deploy options. Pick **one per environment** (e.g. staging, production) and record only the selected ones in [PROJECT.md § Deployment](PROJECT.md#deployment).

### PM2 (SSH)

The project ships with an `ecosystem.config.js` for PM2:

```bash
pm2 start ecosystem.config.js
```

To update a running server by hand, always run the build explicitly. `pnpm install` skips `postinstall` (and its `vp build`) when dependencies are already up to date:

```bash
pnpm install --frozen-lockfile && pnpm run build && pm2 startOrRestart ecosystem.config.js --only vulkano
```

`pm2 deploy` runs the same steps through `post-deploy` in `ecosystem.config.js`.

### Docker

Build and run the production image directly:

```bash
docker build -t vulkano-framework .
docker run --env-file .env -p 8000:8000 vulkano-framework
```

Or use Docker Compose, which reads `.env` for you:

```bash
docker compose up --build
```

By default this only starts the `app` service — set `MONGO_URI` in `.env` to
point at an external MongoDB (Atlas, a managed instance, etc). If you'd
rather run MongoDB locally in a container, start the `local-db` profile
instead:

```bash
docker compose --profile local-db up --build
```

### Coolify

Point Coolify at this repo and pick a build pack in the app settings:

- **Nixpacks** (Coolify's default) — builds from `nixpacks.toml` (Node 26, `pnpm install --frozen-lockfile`, `pnpm run build`, starts with `pnpm run start`).
- **Dockerfile** — builds the repo's `Dockerfile`.
- **Docker Compose** — builds from `docker-compose.yml`, which builds the `Dockerfile`.

`.env` is gitignored and never reaches the build, so set your environment
variables (`PORT`, `MONGO_URI`, `SALT_KEY`, `JWT_SECRET_KEY`, `COOKIES_SECRET_KEY`, etc) in Coolify's
own **Environment Variables** panel for the app — Coolify injects them into
the running container at deploy time.

---

## Support

- [Open an issue](https://github.com/vulkanojs/vulkano-core/issues)
- [Open Collective — Backers](https://opencollective.com/vulkanojs#backers)
- [Buy me a coffee](https://buymeacoffee.com/argordmel)

---

## License

MIT © [Vulkano Team](https://github.com/vulkanojs)
