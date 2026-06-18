---
name: scaffold-webapp
description: Scaffold a new Laravel + Inertia + Vue + shadcn-vue webapp with AGENTS.md and engineering skills. Use when user wants to create a new webapp with this boilerplate stack, or says "scaffold a new webapp", "new laravel project", "bootstrap a webapp".
---

# Scaffold Webapp

Scaffold a new Laravel 13 + Inertia 3 + Vue 3 + TypeScript + Tailwind 4 + shadcn-vue webapp, complete with `AGENTS.md`, Laravel Boost (AI guidelines + MCP + docs API), and the Matt Pocock engineering skills. This is a reusable boilerplate for personal webapps.

## What This Sets Up

- **Laravel 13** (PHP 8.3+) with the official **Vue starter kit** — includes Inertia 3, Vue 3 Composition API, TypeScript, Tailwind 4, shadcn-vue (new-york style, neutral base), Laravel Fortify (auth), Wayfinder (type-safe routing)
- **Laravel Boost** (`laravel/boost` dev dep) — AI guidelines for the Laravel ecosystem, on-demand agent skills (`inertia-vue-development`, `wayfinder-development`, `tailwindcss-development`, etc.), an MCP server (app info, DB query/schema, logs, docs search), and a Laravel documentation API with semantic search
- **shadcn-vue MCP server** — lets the AI agent browse, search, and install shadcn-vue components from registries via natural language
- **Matt Pocock engineering skills** under `.agents/skills/` — issue tracker, triage, domain docs, TDD, diagnosis, review, etc.
- **Frontend design skill** under `.agents/skills/frontend-design/` — guidance for distinctive, intentional visual design (palette, typography, layout, signature elements) to avoid templated-looking UI
- **Full tooling**: Vite 8, ESLint, Prettier, PHPStan (Larastan), Pint, PHPUnit
- **`AGENTS.md`** at the repo root — Boost's Laravel guidelines + the Matt Pocock `## Agent skills` block + stack info, dev commands, and conventions
- **Agent config docs** under `docs/agents/` (issue tracker, triage labels, domain docs)
- **pnpm** as the JS package manager, **SQLite** for local dev
- **Git** initialized with a main branch and an initial commit

## Prerequisites

The host machine needs:
- PHP 8.3+ (`php -v`)
- Composer 2.x (`composer --version`)
- Node 22+ (`node -v`)
- pnpm 10+ (`pnpm -v`)
- Git
- The Laravel installer: `composer global require laravel/installer` (ensure `~/.composer/vendor/bin` is on `$PATH`)
- **Laravel Valet** (assumed installed): `composer global require laravel/valet && valet install`. The project is served at `http://<project-name>.test` — no `php artisan serve` needed.

## Process

### 1. Confirm decisions with the user

Ask (or infer from context) — defaults shown:

- **Project name / directory**: where to scaffold. Default: current directory name.
- **Scaffold in-place vs subdirectory**: in-place is default (scaffold into the target dir directly).
- **Package manager**: pnpm (default). Alternatives: npm, bun, yarn.
- **Database**: SQLite (default). Alternatives: mysql, mariadb, pgsql, sqlsrv.
- **Issue tracker**: local markdown (default for solo/no-remote). Alternatives: GitHub, GitLab, other.
- **Triage labels**: defaults (`needs-triage`, `ready-for-agent`, `ready-for-human`, `wontfix`). Drop `needs-info` for solo projects.
- **Domain docs layout**: single-context (default). Alternative: multi-context (monorepo).

### 2. Scaffold the Laravel project

If scaffolding in-place and the target directory is **not empty** (e.g. already has `.agents/`, `AGENTS.md`, `docs/`), scaffold into a temp dir first, then move files in preserving existing config:

```bash
# Create in a temp location
TMPDIR=$(mktemp -d)
laravel new "$TMPDIR/app" --vue --pnpm --boost --no-interaction --force --database=sqlite

# Move into target, excluding node_modules/vendor/.env (reinstall in place)
rsync -a --exclude='node_modules' --exclude='vendor' --exclude='.env' "$TMPDIR/app/" /path/to/target/

# Clean up temp
rm -rf "$TMPDIR"
```

If the target directory **is empty**, scaffold directly:

```bash
laravel new /path/to/target --vue --pnpm --boost --no-interaction --force --database=sqlite
```

> **Why temp + rsync?** The Laravel installer refuses to run in a non-empty directory. Scaffolding elsewhere and moving files in lets us preserve any existing `AGENTS.md`, `docs/`, `.agents/`, or other config the user already has.

### 3. Install dependencies and prepare database

```bash
composer install --no-interaction --prefer-dist
pnpm install
cp .env.example .env
php artisan key:generate --ansi
touch database/database.sqlite
php artisan migrate --force --ansi
```

### 4. Install Laravel Boost

The `--boost` flag added `laravel/boost` to `composer.json` (dev). Now generate the AI guidelines, agent skills, and MCP server config:

```bash
php artisan boost:install
```

`boost:install` is **interactive** — it prompts you to select your coding agents (Claude Code, Cursor, Codex, Gemini CLI, Copilot, Junie) and which features to enable (guidelines, skills, MCP). For this stack, select at minimum:

- **Claude Code** (or your agent of choice)
- **Guidelines** — generates Laravel ecosystem best-practice instructions
- **Skills** — installs on-demand skills like `inertia-vue-development`, `wayfinder-development`, `tailwindcss-development`
- **MCP** — registers the `laravel-boost` MCP server (exposes app info, DB query/schema, logs, and the Laravel docs search API)

This generates:
- `AGENTS.md` (and/or `CLAUDE.md`) — Boost's Laravel guidelines. **Keep this file** — we'll merge the Matt Pocock skills block into it in step 7.
- `.mcp.json` — MCP server registration
- `boost.json` — Boost configuration
- `.ai/guidelines/` and `.ai/skills/` — published guidelines and skills

> **Gitignore note:** Boost's generated files (`.mcp.json`, `boost.json`, `.ai/`) are regenerable via `boost:install` / `boost:update`. You may gitignore them. However, **keep `AGENTS.md` in git** — it's hand-merged with the Matt Pocock skills config and not purely generated.

### 5. Configure the shadcn-vue MCP server

Register the shadcn-vue MCP server so the AI agent can browse, search, and install shadcn-vue components from registries via natural language (e.g. "add a button and dialog", "build a login form using shadcn components"):

```bash
pnpm dlx shadcn-vue@latest mcp init --client opencode
```

This writes an `opencode.json` at the repo root:

```json
{
    "$schema": "https://opencode.ai/config.json",
    "mcp": {
        "shadcnVue": {
            "type": "local",
            "enabled": true,
            "command": ["npx", "shadcn-vue@latest", "mcp"]
        }
    }
}
```

The MCP server reads registry config from `components.json` (already present from the Vue starter kit). No extra setup is needed for the default shadcn/ui registry; add custom registries to `components.json` later if needed. Docs: https://www.shadcn-vue.com/docs/mcp

### 6. Verify the scaffold

Run these to confirm everything is green before proceeding:

```bash
pnpm run build        # Frontend build (warnings from @vueuse PURE annotations are benign)
pnpm run types:check  # vue-tsc — no output = pass
composer lint:check   # Pint — "passed" = pass
php artisan route:list # Should show ~44 routes (auth, settings, dashboard)
```

### 7. Install engineering skills (Matt Pocock)

If the skills aren't already present under `.agents/skills/`, install them. The skills live in `skills-lock.json` and are synced via the opencode skills mechanism. Run the `setup-matt-pocock-skills` skill to configure:

- `AGENTS.md` — `## Agent skills` block (issue tracker, triage labels, domain docs)
- `docs/agents/issue-tracker.md` — where issues live and how to read/write them
- `docs/agents/triage-labels.md` — label vocabulary mapping
- `docs/agents/domain.md` — domain doc consumer rules

For a solo local-markdown project (the default), the four triage roles are: `needs-triage`, `ready-for-agent`, `ready-for-human`, `wontfix` (drop `needs-info`).

> **Merging with Boost's `AGENTS.md`:** Step 4 generated `AGENTS.md` with Boost's Laravel guidelines. The `setup-matt-pocock-skills` skill edits `AGENTS.md` too — it adds a `## Agent skills` block. **Merge, don't overwrite.** If Boost's `AGENTS.md` already exists, insert the `## Agent skills` block (issue tracker, triage labels, domain docs) at the top or in a sensible location, preserving Boost's guideline content below. Then proceed to step 9 to append the stack sections.

### 8. Copy the frontend-design skill

Copy the `frontend-design/SKILL.md` file from this ai-skills repo into the project's `.agents/skills/` directory so the agent has distinctive visual-design guidance when building UI:

```bash
mkdir -p /path/to/project/.agents/skills/frontend-design
cp /path/to/ai-skills/frontend-design/SKILL.md /path/to/project/.agents/skills/frontend-design/SKILL.md
```

This skill (sourced from anthropics/skills) guides the agent toward intentional, non-templated visual design — palette, typography, layout, signature elements — and is invoked automatically when the agent builds or reshapes UI. It lives alongside the Matt Pocock skills under `.agents/skills/` and is discovered by opencode via its frontmatter.

### 9. Write AGENTS.md stack sections

After the `## Agent skills` block (and below any Boost guideline content), add sections documenting the stack, dev commands, and conventions. See the `AGENTS.md` in this repo for the exact content to copy. Key sections:

- `## Stack` — Laravel 13, Inertia 3, Vue 3, TS, Tailwind 4, shadcn-vue, Fortify, Wayfinder, Boost
- `## Development` — `composer dev`, `pnpm run dev`, `pnpm run build`, `pnpm run build:ssr`
- `## Linting & Testing` — PHP (lint, lint:check, types:check, test) and JS (lint, lint:check, types:check, format)
- `## Conventions` — pages in `resources/js/pages/`, Wayfinder actions gitignored, shadcn-vue via `npx shadcn-vue@latest add`, layouts in `resources/js/layouts/`
- `## Commits` — the project's commit discipline (see step 10 for the exact content)

### 10. Initialize git and commit

```bash
git init -b main
git add -A
git commit -m "Initial commit: Laravel 13 + Vue + Inertia + shadcn-vue scaffold"
```

This initial commit captures the scaffold as a clean baseline before any feature work begins.

**Commit discipline going forward:** the `## Commits` section in `AGENTS.md` (added in step 9) instructs the agent on how to commit as it works. Use this content:

```markdown
## Commits

Make reasonable, meaningful commits at logical endpoints of work — not after every file change, and not at the end of a long uncommitted stretch. A good commit is one that, if reverted, would remove a single coherent unit of progress.

### When to commit

- After completing a self-contained piece of work: a working route + page, a passing test, a configured tool, a finished UI section
- After a logical sub-step within a larger feature when the intermediate state is itself coherent and passing
- After resolving a bug or failing test, once the fix is verified

### When NOT to commit

- Mid-refactor when the code is in a broken or half-wired state
- After only cosmetic changes that don't form a meaningful unit on their own (batch them with the next substantive change)
- Before the work has been verified — run lint/type checks/tests relevant to the change and confirm they pass before committing

### Commit messages

Write commit messages in the imperative mood ("Add note editor", not "Added note editor"). Keep the subject line under 72 characters. Add a body when the why isn't obvious from the diff.

### Staging

Stage only the files that belong to the logical unit of work — don't `git add -A` reflexively. Inspect `git status` and `git diff` before committing to confirm what's being captured.
```

Agents working in this repo should read this section and follow it. Update it if the project adopts a different convention (e.g. conventional commits, scoped prefixes).

### 11. Park with Valet for live preview

Assuming Laravel Valet is installed, park the parent directory (or link the project) so the user can preview the app live at `http://<project-name>.test`:

**Option A — Park the parent directory** (recommended if the user keeps multiple projects in one folder, e.g. `~/Projects`):

```bash
cd ~/Projects
valet park
```

Every subdirectory is now served as `<directory-name>.test`. The new project is immediately available at `http://<project-name>.test` with no per-project command.

**Option B — Link the single project** (if the user prefers per-site control):

```bash
cd /path/to/project
valet link
```

This serves the project at `http://<project-name>.test` (based on the directory name). To use a custom hostname: `valet link custom-name`.

**Optional — secure with TLS:**

```bash
valet secure <project-name>
```

Serves the site over HTTPS at `https://<project-name>.test`.

Verify the site loads by opening `http://<project-name>.test` in a browser — the Laravel welcome page should appear (or the Fortify login at `/login`).

> **Dev workflow with Valet:** Valet serves the Laravel app via Nginx — no `php artisan serve` needed. For frontend HMR, run `pnpm run dev` in a separate terminal. For queue workers and live logs, run `php artisan queue:listen` and `php artisan pail` as needed. (`composer dev` bundles all of these including `artisan serve`, which is redundant under Valet — prefer running just `pnpm run dev` plus any queue/pail processes you need.)

### 12. Done

Tell the user:
- The scaffold is ready and verified (build, types, lint all pass)
- Laravel Boost is installed — guidelines, skills, and MCP server are active
- The frontend-design skill is installed — the agent will apply distinctive visual-design guidance when building UI
- The site is live at `http://<project-name>.test` via Valet — open it to verify
- Dev workflow: run `pnpm run dev` for Vite HMR (Valet serves Laravel; no `artisan serve` needed). Add `php artisan queue:listen` / `php artisan pail` if the work needs them.
- Where to find pages (`resources/js/pages/`), layouts (`resources/js/layouts/`), routes (`routes/web.php`)
- How to add shadcn-vue components: `npx shadcn-vue@latest add <component>`
- How to update Boost resources after ecosystem updates: `php artisan boost:update`
- That `AGENTS.md` and `docs/agents/` are configured for the engineering skills

## Notes

- The Vue starter kit's `components.json` is preconfigured for shadcn-vue: `new-york-v4` style, `neutral` base color, `lucide` icon library.
- `resources/js/actions/`, `resources/js/routes/`, and `resources/js/wayfinder/` are **gitignored** — Wayfinder regenerates them at build time.
- The starter kit includes two layout variants (sidebar/header for app, simple/card/split for auth) — switch by editing the import in `AppLayout.vue` / `AuthLayout.vue`.
- Laravel 13 uses **Fortify** (not Breeze) for auth in the starter kits. Fortify provides the backend; the Vue pages handle the frontend.
- **Boost + Matt Pocock skills coexistence:** Boost provides Laravel-ecosystem guidelines (loaded upfront) and on-demand skills (e.g. `inertia-vue-development`). Matt Pocock's skills provide workflow/process skills (triage, TDD, diagnosis, review). They don't overlap — Boost knows Laravel; Matt Pocock's skills know how to run an engineering process. Keep both.
- **Updating Boost:** run `php artisan boost:update` after upgrading Laravel ecosystem packages to refresh guidelines/skills. Add `"@php artisan boost:update --ansi"` to Composer's `post-update-cmd` to automate this.
- **Boost MCP in Claude Code:** support is usually enabled automatically by `boost:install`. If not, run `claude mcp add -s local -t stdio laravel-boost php artisan boost:mcp`.
- **Two MCP servers:** Boost (Laravel ecosystem) and shadcn-vue (component registry) are independent MCP servers — Boost's is registered in `.mcp.json`, shadcn-vue's in `opencode.json`. Both can run simultaneously.
