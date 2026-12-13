# Security Policy

passgenX derives passwords, so security reports get priority over everything else.

## Supported versions

Only the latest release receives security fixes.

| Version | Supported |
|---------|-----------|
| 0.1.x   | ✅        |
| < 0.1   | ❌        |

## Reporting a vulnerability

**Please don't open a public issue for security problems.**

Email **github@rajan.dev** with:

- a description of the issue and its impact
- steps to reproduce (use dummy master passwords and identifiers, never real ones)
- the passgenX version (`bin/passgenx --version`), Ruby version and OS

You'll get a reply as soon as possible. Once a fix is ready, it ships in a new release and the report is credited in `CHANGELOG.md`, unless you'd rather stay anonymous.

## Scope

In scope:

- weaknesses in how passwords are derived (`lib/passgenx/generator.rb`)
- leaks of the master password (terminal echo, logs, error messages)
- vault file handling (`~/.passgenx/vault.yml`)

Out of scope:

- a weak master password chosen by the user
- an attacker who already has access to the user's machine or home directory
