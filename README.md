# ai-skills

A collection of [agent skills](https://agentskills.io/) for AI coding assistants (opencode, Claude Code, Cursor, etc.). Each skill is a folder containing a `SKILL.md` with YAML frontmatter and Markdown instructions.

## Skills

### scaffold-webapp

Scaffolds a new **Laravel 13 + Inertia 3 + Vue 3 + TypeScript + Tailwind 4 + shadcn-vue** webapp with everything wired up:

- Official Laravel Vue starter kit (Fortify auth, Wayfinder routing, shadcn-vue new-york/neutral)
- Laravel Boost (AI guidelines, on-demand skills, MCP server, docs API)
- shadcn-vue MCP server (browse/install components via natural language)
- Matt Pocock engineering skills (triage, TDD, diagnosis, review, etc.)
- frontend-design skill (distinctive visual design guidance)
- `AGENTS.md` with stack info, dev commands, conventions, and commit discipline
- pnpm, SQLite, git initialized, live preview via Laravel Valet

**When to use it:** "scaffold a new webapp", "new laravel project", "bootstrap a webapp".

### frontend-design

Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults. Sourced from [anthropics/skills](https://github.com/anthropics/skills).

**When to use it:** building or reshaping UI — invoked automatically by the agent via frontmatter description matching.

## How to install a skill

Agent skills are discovered from the filesystem. To make a skill available to your AI assistant, copy its folder into your project's `.agents/skills/` directory:

```bash
# From this repo, copy a skill into your project
cp -r scaffold-webapp /path/to/project/.agents/skills/scaffold-webapp
cp -r frontend-design /path/to/project/.agents/skills/frontend-design
```

The assistant reads each `SKILL.md`'s frontmatter (`name` + `description`) and activates the skill when the user's request matches. No registration step is needed — just drop the folder in.

### Installing with opencode

opencode discovers skills from `.agents/skills/` automatically. Clone or copy this repo's skill folders into your project's `.agents/skills/` and restart the session.

### Installing with Claude Code

Claude Code reads `CLAUDE.md` / `AGENTS.md` and discovers skills under `.claude/skills/` or `.agents/skills/`. Copy the skill folder in and reference it from your `AGENTS.md` if you want to ensure it's loaded.

## How to use scaffold-webapp

This skill is designed to be invoked from within an opencode (or Claude Code) session running in the directory where you want the new project. It is **prompt-driven, not a shell script** — the agent reads `SKILL.md` and executes the 12-step process interactively.

### Prerequisites

Install once on your machine:

```bash
# PHP 8.3+, Composer, Node 22+, pnpm 10, git (assumed present)
composer global require laravel/installer   # laravel CLI
composer global require laravel/valet       # local dev server
valet install                               # one-time Valet setup
```

Ensure `~/.composer/vendor/bin` is on your `$PATH`.

### Scaffold a new project

1. Create and enter the target directory (or use an existing one — existing config like `AGENTS.md`, `.agents/`, `docs/` is preserved):

   ```bash
   mkdir ~/Projects/my-new-app && cd ~/Projects/my-new-app
   ```

2. Start an opencode session in that directory and ask it to scaffold:

   > Scaffold a new webapp here using the scaffold-webapp skill.

3. The agent will:
   - Confirm a few decisions (project name, package manager, database, issue tracker, triage labels, domain docs layout) — defaults are sensible for a solo project
   - Run `laravel new` with the Vue starter kit + Boost
   - Install dependencies, prepare SQLite, configure the shadcn-vue MCP server
   - Install the Matt Pocock engineering skills and copy in the frontend-design skill
   - Write `AGENTS.md` (Boost guidelines + agent skills block + stack/convention/commit sections)
   - Init git with a baseline commit
   - Park the project with Valet so it's live at `http://my-new-app.test`

4. When it finishes, open `http://my-new-app.test` to verify, then run `pnpm run dev` for Vite HMR and start building.

### What you get

```
my-new-app/
├── AGENTS.md                      # Boost + agent skills + stack + commit discipline
├── .mcp.json                      # Laravel Boost MCP server
├── opencode.json                  # shadcn-vue MCP server
├── components.json                # shadcn-vue config (new-york, neutral)
├── .agents/skills/                # Matt Pocock skills + frontend-design
├── docs/agents/                   # issue-tracker, triage-labels, domain docs
├── app/                           # Laravel backend (Fortify, models, etc.)
├── resources/js/                  # Vue 3 + Inertia pages, layouts, components
├── routes/web.php                 # Routes (Inertia::render)
└── ...                            # Full Laravel + Vite toolchain
```

## How to use frontend-design

This skill activates automatically when the agent builds or reshapes UI. No explicit invocation needed — the agent matches the request against the skill's description and applies the guidance (ground design in the subject, deliberate palette/typography choices, one signature element, restraint, plain-language copy).

To force it on for a specific task, mention it directly:

> Use the frontend-design skill to redesign the dashboard page.

## License

See [LICENSE.md](LICENSE.md).
