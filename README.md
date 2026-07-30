# Claude Code Project Template

A reusable starting scaffold for any new Claude Code project. Works in two modes:

- **DEV mode** — building/modifying software (features, fixes, refactors).
- **ANALYSIS mode** — investigating an existing codebase/project and producing a written technical or business analysis deliverable, without changing code.

## Prerequisites

- [Claude Code](https://code.claude.com) installed and working (`claude` runs
  in a terminal).
- `git`.

## Quick start (new project)

1. Copy this whole folder into your new project directory.
2. Open `CLAUDE.md` and fill in the `<PROJECT SETUP>` block at the top
   (mode, stack, domain, conventions).
3. Delete whichever of `src/` or `analysis/` you don't need (keep both if
   the project will do both over time).
4. Start Claude Code in the project root. It auto-loads `CLAUDE.md` as
   persistent context.
5. Use the slash commands in `.claude/commands/` to drive the two modes:
   - `/implement` — plan → approve → build, one step at a time (DEV mode)
   - `/review` — code review pass on a diff or file set
   - `/analyze` — investigate a codebase/domain and produce findings (ANALYSIS mode)
   - `/report-technical` — turn findings into a technical analysis doc
   - `/report-business` — turn findings into a business-facing analysis doc

## Using this with an existing codebase

This template sits **on top of** an existing repo — it does not replace its
structure.

1. Copy `CLAUDE.md`, `.claude/`, `docs/`, and `analysis/` into the root of the
   existing repo, alongside the code that's already there.
2. Delete `src/`, `tests/` — those are placeholders for a repo built from
   scratch. Your existing code keeps its real layout and names.
3. Fill `CLAUDE.md`'s `<PROJECT SETUP>` block with the real stack/repo type,
   and write the *actual* existing structure into `docs/architecture.md` —
   don't leave it generic, it's what Claude treats as ground truth.
4. On a large existing repo, don't let the first session scan everything.
   Point Claude at the specific module/flow you're working on; let
   `.claude/TOKEN_ECONOMY.md`'s narrow-read rule keep exploration scoped.

## Permissions & security

- **`.claude/settings.json`** (checked into git, applies to everyone who
  uses this project) allows most tools by default so you're not approving
  every action, but explicitly **denies**: destructive commands (`rm -rf`,
  force-push, `sudo`), network calls from the shell (`curl`/`wget`), reading
  secret/credential files (`.env`, `*.pem`, `*.key`, SSH/AWS config), and
  editing its own settings file. `deny` always wins, even over `allow`.
  This works the same way on every OS — no platform-specific setup needed.
- **Known limitation, on any platform:** the file-path deny rules
  (`Read(./.env)`, `Read(./.ssh/**)`, etc.) block Claude's built-in Read/Edit
  tools, but don't stop a Bash command from reading the same file directly
  (e.g. `cat .env` or `type .env`). Because of this, don't rely on these
  rules as the reason it's safe to keep real secrets in the repo — keep
  secrets out of the project entirely (environment variables set outside
  it, or a secrets manager), and treat the deny rules as a guardrail against
  accidents, not a hard boundary against a determined or manipulated agent.
- **`.gitignore`** stops secrets from ever reaching git in the first place
  (`.env`, `*.pem`, `.aws/`, `.ssh/`, `.claude/settings.local.json`, etc.).

**Still getting asked for permission constantly?** Check `.claude/settings.json`
— confirm the action you're doing matches something in `allow` and isn't
sitting in `ask` (there shouldn't be an `ask` list by default in this
template; if one's been added back, that's the source of repeated prompts).

## Folder map

```
CLAUDE.md                     Persistent project context (read every session, kept short)
.claude/settings.json         Tool permissions, default behaviors
.claude/TOKEN_ECONOMY.md      Rules to minimize token usage (read for large tasks)
.claude/commands/             Slash commands (the two workflows above)
.claude/agents/               Subagents Claude Code can delegate to
docs/                         Architecture notes + Architecture Decision Records
analysis/templates/           Output templates for technical / business reports
analysis/outputs/             Generated reports land here (gitignored by default)
scripts/                      Optional dev-mode helper scripts
src/, tests/                  Standard dev-mode application layout (optional)
```

## Design principles baked into this template

- **One persistent context file (`CLAUDE.md`)**, not scattered notes — Claude Code reads it automatically every session.
- **Explicit mode switch** at the top of `CLAUDE.md` so Claude never guesses whether it should be writing code or writing a report.
- **Step-by-step approval workflow** for changes — plan first, wait for a go-ahead, apply one unit of change at a time, rather than large unreviewed diffs.
- **Deliverables are copy-paste-ready and complete** — no "insert your logic here" placeholders in generated output.
- **Analysis output is templated**, so a technical analysis and a business analysis always have the same shape and are easy to compare across projects.
- **Subagents are scoped narrowly** (reviewer, technical analyst, business analyst) so each one has a single job and a predictable output format.
- **Token usage is actively managed, not incidental.** `CLAUDE.md` (loaded
  every session) holds only rules and pointers, never the full workflow —
  that detail lives once, in the relevant command file, loaded only when
  that command runs. `.claude/TOKEN_ECONOMY.md` is the single source of
  truth for read/write/output discipline; commands and subagents reference
  it instead of repeating it.
- **Security is layered, not incidental, and OS-independent.** Broad
  permissions for low friction, explicit deny rules for destructive
  commands, network calls, and secret files, and secrets kept out of git
  via `.gitignore` — all pure config, no platform-specific setup required.