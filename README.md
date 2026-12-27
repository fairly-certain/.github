# Fairly Certain Shared GitHub Actions

Shared reusable workflows, composite signing actions, and runner policy for the `fairly-certain` GitHub organisation.

## Two-Plane Runner Architecture

| Plane | Scope | Provider | Approved `runs-on` labels |
|---|---|---|---|
| **Everyday CI (Linux x64)** | PRs, `push: main`, CBOM, guards, unit/integration tests (`contents: read`, zero signing secrets) | [Coreload](https://coreload.com/) | `coreload-lite-4vcpu-8gb`, `coreload-fast-2core-4thread-8gb`, `coreload-fast-4core-4thread-16gb` |
| **Everyday CI (macOS 26 / iOS 26)** | PRs, `push: main`, Xcode/Swift/Rust/Blood Apple checks (`contents: read`, zero signing secrets) | [Groundbox](https://groundbox.dev/) | `groundbox-macos-6vcpu`, `groundbox-macos` |
| **Trusted Release & Signing Plane** | `v*` tags, signed canaries, notarisation, Ed25519 signatures, GitHub Releases | [Avrea](https://avrea.com/) | `avrea-ubuntu-24.04-2-vcpu`, `avrea-ubuntu-24.04-4-vcpu`, `avrea-ubuntu-24.04-8-vcpu`, `avrea-ubuntu-24.04-arm-4-vcpu-8gb`, `avrea-ubuntu-24.04-arm-4-vcpu`, `avrea-macos-26-8-vcpu`, `avrea-windows-2025-4-vcpu`, `avrea-windows-2025-8-vcpu` |

## Reusable Workflows

- `.github/workflows/reusable-check-linux.yml`: Coreload Linux x64 check runner supporting Python, uv, Bun, Node/pnpm, Rust, and apt packages.
- `.github/workflows/reusable-check-macos.yml`: Groundbox macOS 26 check runner supporting Swift/Xcode, Python, Rust, Homebrew, and Blood.
- `.github/workflows/reusable-check-blood.yml`: Paired Coreload Linux x64 + Groundbox macOS 26 workflow for Blood projects. Requires a canonical `vX.Y.Z` (or `vX.Y.Z-prerelease`) `blood-version` verified against `SHA256SUMS.txt`. By default (`cache-blood: true`), caches the pinned Blood toolchain (`~/.blood/toolchains/<version>`), explicit reusable Blood cache paths (`~/.cache/blood/objs`, `~/.cache/blood/v1/pkgs`, `~/.cache/blood/k2-std`, `~/.cache/blood/toolchain`, and external `BLOOD_DB` at `~/.cache/blood-ci-db`, excluding `~/.cache/blood/plan.key`), and OS-major/weekly-bucketed macOS Homebrew bottle downloads (`~/Library/Caches/Homebrew/downloads`). Set `cache-blood: false` on any public repository that fetches private Blood modules, handles secrets, or can emit sensitive test output (since `BLOOD_DB` may retain test failure output).
- `.github/workflows/reusable-cbom.yml`: Coreload Lite CycloneDX 1.6 CBOM generation and artifact upload.
- `.github/workflows/reusable-release-publish.yml`: Avrea-hosted checksum/signature verification and atomic GitHub Release publisher.

## Composite Actions

- `.github/actions/macos-sign-notarize`: Temporary keychain import, hardened runtime `codesign`, optional `notarytool` submission, and stapling (used on Avrea `avrea-macos-26-8-vcpu` release jobs).
- `.github/actions/ed25519-sign`: OpenSSL 3 raw Ed25519 signing and verification producing `<archive>.sig` (64 bytes).

## Actionlint Runner Allowlist

Copy or reference `actionlint.yaml` in repositories that run `actionlint` in CI.
