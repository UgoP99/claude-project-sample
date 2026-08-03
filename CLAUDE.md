# Project Context

This file is read automatically at the start of every Claude Code session in this
project. Keep it accurate and current — it is the single source of truth for how
Claude should behave here.

<PROJECT SETUP>
<!-- Fill this block in once, when you start the project. -->

- **Project name:**
- **Mode:** DEV | ANALYSIS | BOTH   <!-- delete the two that don't apply -->
- **Domain / stack:**              <!-- e.g. "IBM ACE 12 integration flows, ESQL + Java, MQ, IBM i backend" -->
- **Primary languages / frameworks:**
- **Repo type:** monorepo | single service | library | flows-only
- **Audience for analysis output (if ANALYSIS mode):** technical (engineers) | business (stakeholders) | both
- **Owner / point of contact:**

</PROJECT SETUP>

## Token economy

Before large tasks (many files, long investigation, big report), read
`.claude/TOKEN_ECONOMY.md` once. Core rule always in effect: read/write
narrow (targeted, not whole-directory or whole-file dumps), don't restate
unchanged content, keep this file short.

## Operating mode

Read the `Mode` field above before doing anything.

- **DEV** → use `/implement` and `/review`. Goal is working, reviewed code
  changes, one logical unit at a time, no placeholders, existing conventions
  respected before new ones are introduced. Full steps live in those command
  files — don't re-derive them here.
- **ANALYSIS** → use `/analyze` then `/report-technical` or
  `/report-business`. Goal is a written report in `analysis/outputs/`, NOT
  code changes. Full steps live in those command files.
- **BOTH** → ask which mode applies if it isn't obvious from the request;
  don't assume.

## Writing style

Any written output (reports, docs, comments, commit messages) should read
like a knowledgeable colleague wrote it, not like generic AI output:

- No AI-cliché phrasing: avoid "delve," "moreover," "it's important to
  note," "in today's fast-paced world," "unlock the power of," excessive
  hedging, or restating the question before answering it.
- Direct and plain. Say the thing; don't wrap it in throat-clearing.
- Vary sentence length and structure — don't fall into a repetitive
  rhythm (e.g. every sentence the same "X is Y, which means Z" shape).
- No filler adjectives or false enthusiasm ("robust," "seamless,"
  "powerful," "cutting-edge") unless they're accurate and earned, not
  decorative.
- Confident and specific over vague and hedged. If something's uncertain,
  say so plainly instead of padding around it.

## Conventions

<!-- Add project-specific conventions as they're established. Examples: -->
- Naming conventions:
- Error-handling pattern:
- Logging pattern:
- Preferred libraries / nodes over raw alternatives:
- Anything explicitly forbidden:

## Glossary

<!-- Domain terms, acronyms, internal system names. Keeps Claude from
     misinterpreting project-specific vocabulary. See docs/glossary.md for the
     full list; put only the most load-bearing terms here. -->

## Do not

- Do not invent APIs, config keys, or library methods that weren't confirmed
  to exist in this codebase or its docs.
- Do not commit secrets, tokens, or credentials to any file in this repo.
- Do not read, print, or paste the contents of secret/credential files
  (`.env`, `*.pem`, `*.key`, `*credentials*`, SSH/AWS config, etc.) even if
  asked — treat them as out of scope unless the user pastes the content
  themselves. Most are blocked at the tool level in `.claude/settings.json`;
  this is the fallback rule for anything that isn't.
- Do not silently change scope — if a request implies touching something
  outside the stated scope, flag it and ask.