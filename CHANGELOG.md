# Changelog

All notable changes to this project will be documented in this file.

## [0.4.4] - 2026-12-23

### Testing

- Fix clippy assert_is_empty lint ([#136](https://github.com/sassman/cargo-codesign-rs/pull/136))

### Miscellaneous

- Bump taiki-e/install-action from 2.85.11 to 2.85.13 ([#70](https://github.com/sassman/cargo-codesign-rs/pull/70))
- Bump taiki-e/install-action from 2.85.13 to 2.86.3 ([#75](https://github.com/sassman/cargo-codesign-rs/pull/75))
- Bump taiki-e/install-action from 2.86.3 to 2.87.0 ([#79](https://github.com/sassman/cargo-codesign-rs/pull/79))
- *(deps)* Update lock file
- Bump taiki-e/install-action from 2.87.0 to 2.87.12 ([#91](https://github.com/sassman/cargo-codesign-rs/pull/91))
- Bump taiki-e/install-action from 2.87.12 to 2.90.4 ([#124](https://github.com/sassman/cargo-codesign-rs/pull/124))

### Deps

- Bump getrandom from 0.4.2 to 0.4.3 ([#71](https://github.com/sassman/cargo-codesign-rs/pull/71))
- Bump plist from 1.10.0 to 1.10.1 ([#88](https://github.com/sassman/cargo-codesign-rs/pull/88))
- Bump toml from 1.1.4+spec-1.1.0 to 1.1.6+spec-1.1.0 ([#89](https://github.com/sassman/cargo-codesign-rs/pull/89))
- Bump toml from 1.1.6+spec-1.1.0 to 1.2.1+spec-1.1.0 ([#122](https://github.com/sassman/cargo-codesign-rs/pull/122))
- Bump plist from 1.10.1 to 1.10.3 ([#113](https://github.com/sassman/cargo-codesign-rs/pull/113))
- Bump serde_json from 1.0.151 to 1.0.154 ([#110](https://github.com/sassman/cargo-codesign-rs/pull/110))
- Bump thiserror from 2.0.20 to 2.0.21 ([#99](https://github.com/sassman/cargo-codesign-rs/pull/99))
- Bump clap from 4.6.6 to 4.6.7 ([#92](https://github.com/sassman/cargo-codesign-rs/pull/92))
- Bump serde from 1.0.229 to 1.0.230 ([#145](https://github.com/sassman/cargo-codesign-rs/pull/145))



## [0.4.3] - 2026-08-16

### Miscellaneous

- Bump actions/checkout from 6 to 7 ([#44](https://github.com/sassman/cargo-codesign-rs/pull/44))
- Bump taiki-e/install-action from 2 to 2.85.3 ([#59](https://github.com/sassman/cargo-codesign-rs/pull/59))
- Bump taiki-e/install-action from 2.85.3 to 2.85.7 ([#63](https://github.com/sassman/cargo-codesign-rs/pull/63))
- Bump taiki-e/install-action from 2.85.7 to 2.85.11 ([#69](https://github.com/sassman/cargo-codesign-rs/pull/69))

### Security

- Bump clap from 4.6.1 to 4.6.4 ([#54](https://github.com/sassman/cargo-codesign-rs/pull/54))
- Bump serde_json from 1.0.150 to 1.0.151 ([#53](https://github.com/sassman/cargo-codesign-rs/pull/53))
- Bump toml from 1.1.2+spec-1.1.0 to 1.1.3+spec-1.1.0 ([#48](https://github.com/sassman/cargo-codesign-rs/pull/48))

### Deps

- Bump plist from 1.9.0 to 1.10.0 ([#46](https://github.com/sassman/cargo-codesign-rs/pull/46))
- Bump serde from 1.0.228 to 1.0.229 ([#51](https://github.com/sassman/cargo-codesign-rs/pull/51))
- Bump thiserror from 2.0.18 to 2.0.19 ([#50](https://github.com/sassman/cargo-codesign-rs/pull/50))
- Bump clap from 4.6.4 to 4.6.5 ([#61](https://github.com/sassman/cargo-codesign-rs/pull/61))
- Bump toml from 1.1.3+spec-1.1.0 to 1.1.4+spec-1.1.0 ([#57](https://github.com/sassman/cargo-codesign-rs/pull/57))
- Bump base64 from 0.22.1 to 0.23.0 ([#56](https://github.com/sassman/cargo-codesign-rs/pull/56))
- Bump thiserror from 2.0.19 to 2.0.20 ([#68](https://github.com/sassman/cargo-codesign-rs/pull/68))
- Bump base64 from 0.23.0 to 0.23.1 ([#67](https://github.com/sassman/cargo-codesign-rs/pull/67))
- Bump clap from 4.6.5 to 4.6.6 ([#66](https://github.com/sassman/cargo-codesign-rs/pull/66))
- Bump ed25519-dalek from 2.2.0 to 3.0.0 ([#47](https://github.com/sassman/cargo-codesign-rs/pull/47))



## [0.4.2] - 2026-06-03

### Miscellaneous

- Update Cargo.lock dependencies



## [0.4.1] - 2026-05-09

### Features

- `verify --method macos` now handles `.zip` files (extracts and verifies the `.app` inside)
- `verify --method macos` now also runs `stapler validate` to confirm notarization ticket is stapled

## [0.4.0] - 2026-05-08

### Features

- Add `--as zip|dmg` flag to `--app` mode for choosing output format ([#40](https://github.com/sassman/cargo-codesign-rs/pull/40))
  - `--as zip`: produces a zip containing the stapled `.app` (ideal for Homebrew cask)
  - `--as dmg` (default): produces a fully notarized+stapled DMG

### Bug Fixes

- DMG flow now notarizes both `.app` and DMG separately, ensuring both carry stapled tickets

## [0.3.0] - 2026-05-08

### Bug Fixes

- Staple .app before DMG for Homebrew cask gatekeeper ([#37](https://github.com/sassman/cargo-codesign-rs/pull/37))



## [0.2.4] - 2026-04-28

### Bug Fixes

- Prepend ephemeral keychain to user search list (closes #34) ([#35](https://github.com/sassman/cargo-codesign-rs/pull/35))



## [0.2.3] - 2026-04-28

### Bug Fixes

- Pass --keychain explicitly so CI sign step finds imported identity ([#33](https://github.com/sassman/cargo-codesign-rs/pull/33))

### Miscellaneous

- Bump actions/upload-pages-artifact from 4 to 5 ([#28](https://github.com/sassman/cargo-codesign-rs/pull/28))
- Bump mozilla-actions/sccache-action from 0.0.9 to 0.0.10 ([#31](https://github.com/sassman/cargo-codesign-rs/pull/31))

### Security

- Bump plist from 1.8.0 to 1.9.0 ([#32](https://github.com/sassman/cargo-codesign-rs/pull/32))

### Deps

- Bump clap from 4.6.0 to 4.6.1 ([#30](https://github.com/sassman/cargo-codesign-rs/pull/30))



## [0.2.2] - 2026-04-10

### Bug Fixes

- Prevent keychain password disclosure during CI import ([#26](https://github.com/sassman/cargo-codesign-rs/pull/26))



## [0.2.1] - 2026-04-06

### Features

- Auto-add private key to `.gitignore` on keygen ([#22](https://github.com/sassman/cargo-codesign-rs/pull/22))

### Miscellaneous

- Bump actions/deploy-pages from 4 to 5 ([#20](https://github.com/sassman/cargo-codesign-rs/pull/20))

### Security

- Bump toml from 1.0.7+spec-1.1.0 to 1.1.2+spec-1.1.0 ([#24](https://github.com/sassman/cargo-codesign-rs/pull/24))



## [0.2.0] - 2026-03-13

### Features

- Native .DS_Store writer for styled DMG installers ([#14](https://github.com/sassman/cargo-codesign-rs/pull/14))

### Bug Fixes

- Fix DMG to include `/Applications` symlink ([#11](https://github.com/sassman/cargo-codesign-rs/pull/11))

### Security

- Bump clap from 4.5.60 to 4.6.0 ([#13](https://github.com/sassman/cargo-codesign-rs/pull/13))



## [0.1.2] - 2026-03-09

### Bug Fixes

- Release pipeline fails when unix/windows archive outputs are empty



## [0.1.1] - 2026-03-09

### Features

- Add --ci-import-cert and --ci-cleanup-cert to macos subcommand ([#6](https://github.com/sassman/cargo-codesign-rs/pull/6))

### Miscellaneous

- Add MIT and Apache-2.0 license files
- Add release binary assets pipeline
- Bump libc 0.2.182 → 0.2.183
- Add dependabot for nightly cargo and actions updates
- Bump actions/checkout from 4 to 6 ([#3](https://github.com/sassman/cargo-codesign-rs/pull/3))
- Bump actions/upload-pages-artifact from 3 to 4 ([#4](https://github.com/sassman/cargo-codesign-rs/pull/4))

### Deps

- Bump dialoguer, toml; replace rand with rand_core



## [0.1.0] - 2026-03-08

### Features

- Initial project scaffold with clap CLI skeleton
- Sign.toml config data model with serde parsing
- Config file resolution with sign.toml precedence over .cargo/sign.toml
- Ed25519 keypair generation for update signing
- Ed25519 update signing and verification
- Wire cargo sign keygen and update CLI subcommands
- Subprocess execution helper with verbose mode
- MacOS signing pipeline (codesign, DMG, notarize, staple)
- Cargo metadata binary discovery with signed output paths
- Dist-manifest.json parsing for cargo-dist integration
- Cargo sign status with env var and tool checks
- Wire cargo sign macos CLI with app, dmg, and bare binary modes
- Add README with wax-seal banner and project introduction
- TOML generation for cargo codesign init
- Credential walkthrough with env var checks and help links
- Wire cargo codesign init with interactive prompts and credential walkthrough
- Add GitHub Actions workflow templates
- GitHub Actions workflow generation from sign.toml
- Wire cargo codesign workflow CLI
- Windows signing pipeline via Azure Trusted Signing
- Wire cargo codesign windows CLI
- Linux signing pipeline (cosign, minisign, gpg)
- Wire cargo codesign linux CLI
- Add verification functions for all platforms
- Wire cargo codesign verify CLI with multi-method dispatch

### Bug Fixes

- Box toml::de::Error to satisfy result_large_err lint
- Make path assertions platform-agnostic for Windows CI
- Fix fmt
- Resolve clippy lints on Linux CI
- Use correct spctl flags for DMG gatekeeper assessment

### Refactor

- Deduplicate help links in credential report

### Documentation

- Initialize mdbook scaffold with chapter structure
- Write introduction chapter
- Write getting started chapters (installation, init stub, status)
- Write macOS overview and credentials chapters
- Write macOS app mode and bare binary mode chapters
- Write macOS auth modes and troubleshooting chapters
- Write update signing chapters (keygen, signing, integration)
- Write CI integration chapters (GitHub Actions, secrets)
- Write reference chapters (CLI, sign.toml, env vars, exit codes)
- Write stub chapters for Windows and Linux signing
- Update init chapter with wizard walkthrough
- Add Windows and Linux credential setup chapters
- Update workflow generation chapter
- Update Windows and Linux overview chapters
- Add verify chapter and update CLI reference for all commands
- Remove coming soon note on the mdbook

### Styling

- Improve banner readability with sepia background and higher contrast

### Testing

- Add update verification roundtrip tests

### Miscellaneous

- Add GitHub Actions via shared reusable workflow
- Add release-plz for changelog PRs and tag-triggered crates.io publish
- Update repository URLs to sassman/cargo-codesign-rs

### Deps

- Add dialoguer for interactive init prompts

### Rename

- Cargo-sign → cargo-codesign
- Workflow → ci subcommand


