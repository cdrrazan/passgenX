# CLAUDE.md

Project instructions for Claude Code. This repo is built to a production-grade standard from the first commit. Follow everything here unless Rajan says otherwise in the session.

> *Template source: `~/.claude/templates/CLAUDE.md`. Its rules mirror `~/.claude/rules/dev.md`; change both together.*

## Project

- **Name:** passgenX
- **What it is:** Deterministic password generator CLI: derives passwords from a master password, domain and identifier, with an optional local YAML vault for identifiers.
- **Repo:** `cdrrazan/passgenX` · **Visibility:** public
- **Stack:** Ruby 3.4 · plain Ruby CLI (OptionParser, stdlib) · `colorize` · RSpec 3.13 · RuboCop 1.75. Not a gem: there is no gemspec; it runs from `bin/passgenx`.
- **Live / demo:** https://passgenx.builtwith.rsynk.com
- **Author:** Rajan Bhattarai (@cdrrazan) · github@rajan.dev

## Where planning lives

- **Tickets:** GitHub issues

Read freely, and follow links before acting. Creating, moving, completing or commenting needs Rajan's OK for that item.

## Commands

Verified against the repo. Never document a command that doesn't work.

```bash
bundle install            # install deps
bin/passgenx              # run locally (interactive)
bin/passgenx --help       # list flags
bin/passgenx setup        # store a vault identifier for a domain
bundle exec rspec         # tests (RSpec always, never Minitest)
bundle exec rake          # default task: runs the specs
bundle exec rubocop       # lint (existing offenses live in .rubocop_todo.yml)
bundle exec rubocop -a    # safe autocorrect
```

## Repo-specific rules

- **Determinism is sacred.** Never change `Generator::SYMBOLS`, the charset order, the seed format (`domain|master_password|identifier`) or the RNG without Rajan's explicit OK: it changes every password users already rely on. Any such change needs a spec pinning old vs new output and a breaking-change version bump.
- **Never print, log or persist the master password.** It is read with `IO#noecho` and lives only in memory.
- Specs must never touch the real `~/.passgenx/vault.yml`: stub `Passgenx::Vault::VAULT_PATH` to a temp path.
- Don't add entries to `.rubocop_todo.yml`; shrink it as the CLI is refactored.

## How to work in this repo

1. **TDD for all Ruby work, with RSpec.** Write the failing spec first, then the implementation, then refactor. No feature or bug fix lands without a spec.
2. **Before finishing any task:** tests pass, the linter is clean, and docs are updated (README, CONTRIBUTING, CHANGELOG `Unreleased`) if behaviour, flags or commands changed.
3. **Commit only when Rajan asks** ("commit", "commit this"; an approved `/rsynk-dev-ship` plan counts), then in small, atomic commits. If Rajan says "don't commit", "I'll commit" or "review only", leave changes unstaged and hand back suggested commit messages instead. One concern per commit, using Conventional Commits:
   `feat:` `fix:` `refactor:` `test:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`
   Example: `feat(billing): add annual plan toggle`
4. **Branches:**
   - **Base branch:** `develop` if it exists on origin, else `main`. Flow: feature → `develop` → `main`.
     `BASE=$(git ls-remote --exit-code --heads origin develop >/dev/null 2>&1 && echo develop || echo main)`
   - **Never commit directly to `develop` or `main`.** Always: create branch → commit → push → open a PR into `$BASE`. Only exception: Rajan explicitly says "commit to main" (or "straight to main"); then commit and push to `main` that one time.
   - **Branch name:** `type/TICKET-desc` (e.g. `feat/PROJ-123-login-otp`), or `type/desc` when there's no ticket. `type` is the Conventional Commit type.
   - **Push and PRs need Rajan's OK.** Never force-push, never merge a PR.
5. **Ask before:** adding a dependency, changing generated password output, changing public APIs or CLI flags/commands, or any architectural change.
6. **Lead with one recommendation** and its reason; Rajan confirms decisions that shape scope or structure.
7. **Don't guess.** If context is missing, ask. Never invent URLs, credentials, version history or features in docs.

## Code standards

### Naming

- **Ruby:** `snake_case` methods/variables/files · `CamelCase` classes/modules · `SCREAMING_SNAKE_CASE` constants · predicates end in `?` · dangerous methods end in `!` · file paths match constants (Zeitwerk).
- **Names should say what something is or does.** No abbreviations except well-known ones (`id`, `url`, `html`).

### Comments and docs in code

- **YARD** on every class, module and public method: a summary line, plus `@param`, `@return`, `@raise`, and `@example` for non-obvious public APIs.
- **Inline comments explain *why*, not *what*:** business rules, workarounds, edge cases, non-obvious decisions. No noise comments. No commented-out code; git history keeps it.
- When you change code, update its comments in the same commit.

### Ruby CLI

- OptionParser (already used) · stdlib first, minimal dependencies · SemVer via `Passgenx::VERSION` · keep `bin/passgenx` a thin entry point; logic lives in `lib/` so specs can drive it.

## Required repo files

Keep all of these present and accurate. Public-only items are marked (P).

| File | Purpose |
|---|---|
| `README.md` | Badges (real ones only), overview, features, tech stack, architecture (Mermaid), getting started, usage, project structure, contributing, license, funding (P, if fundable), author |
| `LICENSE` | MIT (P). Private repos: none unless Rajan decides otherwise. |
| `CONTRIBUTING.md` | Setup, branching, commit style, code style, tests |
| `CODE_OF_CONDUCT.md` (P) | Contributor Covenant v2.1, contact github@rajan.dev |
| `SECURITY.md` (P) | Supported versions, private reporting |
| `CHANGELOG.md` | Keep a Changelog + SemVer. Add entries under `Unreleased` as you go. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Summary, type, checklist |
| `.github/ISSUE_TEMPLATE/` (P) | Bug/feature issue forms |
| `.github/CODEOWNERS` | `* @cdrrazan` |
| `.github/FUNDING.yml` (P) | Fundable, but not added yet: needs Rajan's sponsor handles |
| `.github/workflows/ci.yml` | RuboCop + RSpec on push/PR |
| `.github/dependabot.yml` | Weekly, grouped minor/patch, open-PR limit 5, for each ecosystem |
| `.editorconfig`, `.gitignore`, `.gitattributes` | Consistent formatting and line endings |
| `.ruby-version` | Pinned runtime |
| `.env.example` | Not needed: the code reads no ENV keys. Add one if that changes. |

## Definition of done

- [ ] Specs written first (RSpec) and passing
- [ ] Linter clean
- [ ] Public methods/classes documented (YARD)
- [ ] README / CONTRIBUTING updated if behaviour, flags or commands changed
- [ ] Generated passwords for existing inputs unchanged (or the break is approved and called out)
- [ ] `CHANGELOG.md` `Unreleased` entry added for user-facing changes
- [ ] Atomic Conventional Commits, no secrets committed
- [ ] CI green

## Never

- Commit secrets, `.env` files, or a real `vault.yml`
- Force-push, or commit directly to `develop` / `main` (unless Rajan explicitly says "commit to main")
- Mix unrelated changes in one commit
- Add dependencies without asking
- Write placeholder images, fake badges, or invented docs content
- Rename public APIs or CLI flags/commands without explicit approval
- Start, stop or restart the app, servers, Docker or background processes unless asked
