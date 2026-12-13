# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Community files: code of conduct, security policy, issue forms, pull request template and CODEOWNERS.
- GitHub Actions CI running RuboCop and RSpec, plus Dependabot for Bundler and GitHub Actions.
- `.editorconfig`, `.gitattributes` and `.ruby-version`.
- YARD examples and missing tags across the public API.

### Changed
- README restructured: architecture diagram, full CLI options, development guide.
- CONTRIBUTING expanded with setup, branch and commit conventions, and code style.

### Fixed
- README claimed no external dependencies (`colorize` is one) and linked a missing `LICENSE.txt`.

## [0.1.0] - 2025-12-27

### Changed
- Converted from Ruby Gem to standalone CLI application.
- Added RSpec for testing.
- Added version management.
- Improved CLI with version flag.
- Added RuboCop for code styling.
