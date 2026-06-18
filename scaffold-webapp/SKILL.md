---
name: scaffold-webapp
description: Scaffold a new Laravel + Inertia + Vue + shadcn-vue webapp with AGENTS.md and engineering skills. Use when user wants to create a new webapp with this boilerplate stack, or says "scaffold a new webapp", "new laravel project", "bootstrap a webapp".
---

# Scaffold Webapp

Scaffold a new Laravel 13 + Inertia 3 + Vue 3 + TypeScript + Tailwind 4 + shadcn-vue webapp, complete with `AGENTS.md` and the engineering skills. This is a reusable boilerplate for personal webapps.

## What This Sets Up

- **Laravel 13** (PHP 8.3+) with the official **Vue starter kit** — includes Inertia 3, Vue 3 Composition API, TypeScript, Tailwind 4, shadcn-vue (new-york style, neutral base), Laravel Fortify (auth), Wayfinder (type-safe routing)
- **Full tooling**: Vite 8, ESLint, Prettier, PHPStan (Larastan), Pint, PHPUnit
- **`AGENTS.md`** at the repo root with stack info, dev commands, and conventions
- **Engineering skills** (Matt Pocock's) installed under `.agents/skills/`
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
laravel new "$TMPDIR/app" --vue --pnpm --no-interaction --force --database=sqlite

# Move into target, excluding node_modules/vendor/.env (reinstall in place)
rsync -a --exclude='node_modules' --exclude='vendor' --exclude='.env' "$TMPDIR/app/" /path/to/target/

# Clean up temp
rm -rf "$TMPDIR"
```

If the target directory **is empty**, scaffold directly:

```bash
laravel new /path/to/target --vue --pnpm --no-interaction --force --database=sqlite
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

### 4. Verify the scaffold

Run these to confirm everything is green before proceeding:

```bash
pnpm run build        # Frontend build (warnings from @vueuse PURE annotations are benign)
pnpm run types:check  # vue-tsc — no output = pass
composer lint:check   # Pint — "passed" = pass
php artisan route:list # Should show ~44 routes (auth, settings, dashboard)
```

### 5. Install engineering skills

If the skills aren't already present under `.agents/skills/`, install them. The skills live in `skills-lock.json` and are synced via the opencode skills mechanism. Run the `setup-matt-pocock-skills` skill to configure:

- `AGENTS.md` — `## Agent skills` block (issue tracker, triage labels, domain docs)
- `docs/agents/issue-tracker.md` — where issues live and how to read/write them
- `docs/agents/triage-labels.md` — label vocabulary mapping
- `docs/agents/domain.md` — domain doc consumer rules

For a solo local-markdown project (the default), the four triage roles are: `needs-triage`, `ready-for-agent`, `ready-for-human`, `wontfix` (drop `needs-info`).

### 6. Write AGENTS.md stack sections

After the `## Agent skills` block, add sections documenting the stack, dev commands, and conventions. See the `AGENTS.md` in this repo for the exact content to copy. Key sections:

- `## Stack` — Laravel 13, Inertia 3, Vue 3, TS, Tailwind 4, shadcn-vue, Fortify, Wayfinder
- `## Development` — `composer dev`, `pnpm run dev`, `pnpm run build`, `pnpm run build:ssr`
- `## Linting & Testing` — PHP (lint, lint:check, types:check, test) and JS (lint, lint:check, types:check, format)
- `## Conventions` — pages in `resources/js/pages/`, Wayfinder actions gitignored, shadcn-vue via `npx shadcn-vue@latest add`, layouts in `resources/js/layouts/`

### 7. Initialize git and commit

```bash
git init -b main
git add -A
git commit -m "Initial commit: Laravel 13 + Vue + Inertia + shadcn-vue scaffold"
```

### 8. Done

Tell the user:
- The scaffold is ready and verified (build, types, lint all pass)
- How to start dev: `composer dev`
- Where to find pages (`resources/js/pages/`), layouts (`resources/js/layouts/`), routes (`routes/web.php`)
- How to add shadcn-vue components: `npx shadcn-vue@latest add <component>`
- That `AGENTS.md` and `docs/agents/` are configured for the engineering skills

## Notes

- The Vue starter kit's `components.json` is preconfigured for shadcn-vue: `new-york-v4` style, `neutral` base color, `lucide` icon library.
- `resources/js/actions/`, `resources/js/routes/`, and `resources/js/wayfinder/` are **gitignored** — Wayfinder regenerates them at build time.
- The starter kit includes two layout variants (sidebar/header for app, simple/card/split for auth) — switch by editing the import in `AppLayout.vue` / `AuthLayout.vue`.
- Laravel 13 uses **Fortify** (not Breeze) for auth in the starter kits. Fortify provides the backend; the Vue pages handle the frontend.
