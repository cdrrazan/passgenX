# passgenX: Deterministic Password Generator CLI 🔐

          .-------------------------------------------------------------------.
          |██████╗  █████╗ ███████╗███████╗ ██████╗ ███████╗███╗   ██╗██╗  ██╗|
          |██╔══██╗██╔══██╗██╔════╝██╔════╝██╔════╝ ██╔════╝████╗  ██║╚██╗██╔╝|
          |██████╔╝███████║███████╗███████╗██║  ███╗█████╗  ██╔██╗ ██║ ╚███╔╝ |
          |██╔═══╝ ██╔══██║╚════██║╚════██║██║   ██║██╔══╝  ██║╚██╗██║ ██╔██╗ |
          |██║     ██║  ██║███████║███████║╚██████╔╝███████╗██║ ╚████║██╔╝ ██╗|
          |╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝ ╚══════╝╚═╝  ╚═══╝╚═╝  ╚═╝|
          '-------------------------------------------------------------------'

                    🔐 Deterministic Password Generator for Rubyists

[![CI](https://github.com/cdrrazan/passgenX/actions/workflows/ci.yml/badge.svg)](https://github.com/cdrrazan/passgenX/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Ruby](https://img.shields.io/badge/Ruby-3.4-CC342D?logo=ruby&logoColor=white)](.ruby-version)

**passgenX** is a secure, deterministic password generator CLI written in Ruby. It derives a password from a master password, a domain and a secret identifier, so you can recreate your passwords *without storing them anywhere*. Great for disaster recovery, or for reducing your dependency on password managers.

- 💡 **Deterministic:** same inputs → same password, on any machine.
- 🧠 **One secret:** remember a single master password.
- 🧱 **Optional local vault** for per-domain identifiers.
- 🔒 **Offline:** nothing is sent over the network, ever.

Website: [passgenx.builtwith.rsynk.com](https://passgenx.builtwith.rsynk.com)

## Table of contents

- [Features](#-features)
- [Tech stack](#-tech-stack)
- [How it works](#-how-it-works)
- [Installation](#-installation)
- [Usage](#-usage)
- [Vault system](#-vault-system)
- [Development](#-development)
- [Project structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

## ✨ Features

| Feature | Details |
|---|---|
| Deterministic generation | SHA-256 seed from `domain \| master password \| identifier`, fed into Ruby's seeded `Random` |
| Custom character sets | Length, casing (`lower` / `upper` / `both`), symbols, digits |
| Identifiers | Multiple passwords per domain (e.g. work and personal accounts) |
| Local vault | Random identifiers stored in `~/.passgenx/vault.yml` |
| Masked input | The master password is read with echo turned off |
| Clipboard | `--copy` copies the password with `pbcopy` (macOS) |
| Hybrid CLI | Pass flags for scripting; anything you leave out is prompted for |

## 🧰 Tech stack

| Component | Version |
|---|---|
| Ruby | 3.4 (see [`.ruby-version`](.ruby-version)) |
| CLI parsing | `OptionParser` (stdlib) |
| Terminal colours | [`colorize`](https://github.com/fazibear/colorize) 1.1 |
| Tests | RSpec 3.13 |
| Lint | RuboCop 1.75 |

## 🧠 How it works

```mermaid
flowchart LR
    U([User]) -->|flags + prompts| CLI[Passgenx::CLI]
    CLI -->|identifier lookup / setup| V[Passgenx::Vault]
    V <-->|YAML| F[("~/.passgenx/vault.yml")]
    CLI -->|domain, master password, identifier| G[Passgenx::Generator]
    G -->|SHA-256 seed| R[Seeded Random]
    R -->|pick from charset| P([Password])
```

1. The CLI collects the domain, master password and identifier. An empty identifier falls back to the vault entry for that domain, then to `default`.
2. `Passgenx::Generator` hashes `domain|master_password|identifier` with SHA-256 and uses the digest as the seed for Ruby's `Random`.
3. Characters are picked from the configured character set using that seeded generator, so the same inputs always give the same password.

> ⚠️ Changing any input (even the identifier) produces a completely different password. Keep your identifiers safe, or keep using the vault.

## 🔧 Installation

Prerequisites: Ruby 3.4 and Bundler.

```bash
git clone https://github.com/cdrrazan/passgenX.git
cd passgenX
bundle install
```

Optionally, put the executable on your `PATH`:

```bash
chmod +x bin/passgenx
ln -s "$(pwd)/bin/passgenx" /usr/local/bin/passgenx
```

## 🚀 Usage

### Generate a password

```bash
bin/passgenx
```

You'll be prompted for:

- Domain
- Master password (masked)
- Identifier (optional; uses the vault entry for the domain, then `default`)
- Length, casing, symbols and digits, unless set with flags

### Options

```text
🔐 Usage: passgenx [options]
        --length LENGTH              Password length (default: 16)
        --case TYPE                  Character case: lower, upper, both (default: both)
        --symbols                    Include symbols
        --no-symbols                 Exclude symbols
        --digits                     Include digits
        --no-digits                  Exclude digits
        --copy                       Copy password to clipboard
    -v, --version                    Show version
    -h, --help                       Display this help message
```

Any option you set with a flag skips its prompt. A length typed at the prompt is clamped to 8–64 characters.

```bash
# 24 characters, no symbols, copied to the clipboard (macOS)
bin/passgenx --length 24 --no-symbols --copy
```

### Store an identifier in the vault

```bash
bin/passgenx setup
```

Generates a random 16-character identifier for the domain you enter and saves it in `~/.passgenx/vault.yml`. Later runs pick it up automatically when you leave the identifier prompt empty.

### Sample session

```text
🌐  Domain: github.com
🔑  Master password:
🆔  Identifier (optional, press Enter to use vault/default):

⚙️  Configuration
📏  Password length (default 16): 20
🔠  Case type? (lower / upper / both) [both]: both
🔣  Include symbols? (y/n) [y]: y
🔢  Include digits? (y/n) [y]: y

🔄 Generating password with length: 20

--------------------------------------------------
✅  Your generated password: xxxxxxxxxxxxxxxxxxxx
--------------------------------------------------
```

## 🗂 Vault system

- The vault lives at `~/.passgenx/vault.yml`.
- `passgenx setup` creates entries; you can also edit the YAML by hand (`domain: identifier`).
- Identifiers never leave your machine. Back the file up: losing an identifier means losing the passwords derived from it.
- If the file is corrupted, passgenX starts with an empty vault instead of crashing.

## 🧪 Development

```bash
bundle install
bundle exec rspec       # tests
bundle exec rubocop     # lint
bin/passgenx            # run locally
```

CI runs RuboCop and RSpec on every push and pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full workflow.

## 📁 Project structure

```text
passgenX/
├── bin/passgenx              # executable entry point
├── lib/
│   ├── passgenx.rb           # loads the library
│   └── passgenx/
│       ├── cli.rb            # option parsing, prompts, output
│       ├── generator.rb      # deterministic password generation
│       ├── vault.rb          # local YAML identifier store
│       └── version.rb        # Passgenx::VERSION
└── spec/                     # RSpec suite
```

## 🤝 Contributing

Bug reports and pull requests are welcome on [GitHub](https://github.com/cdrrazan/passgenX/issues). Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md) first. Security issues go through [SECURITY.md](SECURITY.md), not public issues.

## 🛡 License

Released under the [MIT License](LICENSE).

## 👤 Author

**Rajan Bhattarai** ([@cdrrazan](https://github.com/cdrrazan)) · [cdrrazan.com](https://cdrrazan.com)
