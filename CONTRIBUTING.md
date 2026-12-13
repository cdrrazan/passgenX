# Contributing to passgenX

Thanks for your interest in improving passgenX! Bug reports, ideas and pull requests are all welcome. By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

> **Security issues:** please don't open a public issue. Follow [SECURITY.md](SECURITY.md) instead.

## Ways to contribute

- **Report a bug:** open a [bug report](https://github.com/cdrrazan/passgenX/issues/new/choose) with steps to reproduce. Use dummy master passwords, never real ones.
- **Suggest a feature:** open a feature request first, so we can agree on the approach before you write code.
- **Send a pull request:** see the workflow below.

## Development setup

Prerequisites: Ruby (version in [`.ruby-version`](.ruby-version)) and Bundler.

```bash
git clone https://github.com/cdrrazan/passgenX.git
cd passgenX
bundle install
bin/passgenx --help
```

## Running tests and the linter

```bash
bundle exec rspec          # run the full RSpec suite
bundle exec rake           # same thing: the default Rake task runs the specs
bundle exec rubocop        # lint
bundle exec rubocop -a     # safe autocorrect only
```

CI runs RuboCop and RSpec on every push and pull request. Both must pass before a PR is merged.

Existing RuboCop offenses are recorded in `.rubocop_todo.yml`. Don't add new entries to it: fix new offenses instead, and feel free to shrink the todo file as you clean code up.

## Workflow

1. Fork the repo and create a branch from `main`:
   - Branch name: `type/short-description`, e.g. `feat/clipboard-linux`, `fix/vault-empty-file`.
   - `type` is one of the Conventional Commit types below.
2. **Write the spec first.** Every feature and bug fix needs an RSpec example that fails before your change and passes after it.
3. Keep commits small and atomic, one concern per commit.
4. Run `bundle exec rspec` and `bundle exec rubocop` locally.
5. Add an entry under `Unreleased` in [`CHANGELOG.md`](CHANGELOG.md) for anything user-facing.
6. Open a pull request against `main` and fill in the template.

### Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add --copy support for Linux via xclip
fix(vault): handle an empty vault file
docs: document the --no-digits flag
```

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `chore`, `build`, `ci`, `perf`.

## Code style

- RuboCop config lives in [`.rubocop.yml`](.rubocop.yml): single-quoted strings, 120-character lines.
- Every file starts with `# frozen_string_literal: true`.
- **Naming:** `snake_case` methods, variables and files · `CamelCase` classes and modules · `SCREAMING_SNAKE_CASE` constants · predicate methods end in `?` · methods that mutate or persist end in `!` · file paths match constant names (`Passgenx::Vault` → `lib/passgenx/vault.rb`).
- **Docs:** YARD comments on every class, module and public method (`@param`, `@return`, `@raise`, plus `@example` where usage isn't obvious).
- **Comments explain why, not what.** Business rules, edge cases and non-obvious decisions deserve a comment; restating the code doesn't.
- **Dependencies:** stdlib first. Open an issue before adding a gem.

## Determinism is a hard rule

passgenX only works if the same inputs always produce the same password. Any change to `Passgenx::Generator` (character sets, symbol list, seed format, RNG) changes passwords people already rely on. Such a change needs:

- an issue discussing it first,
- a spec that pins the old and new output,
- a clear note in the PR and in `CHANGELOG.md`, and a version bump that marks it as a breaking change.
