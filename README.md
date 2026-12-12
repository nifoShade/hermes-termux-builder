# Hermes Termux Builder

This repository builds **Termux `.deb` packages for Android ARM64** from
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).
It currently contains GitHub Actions workflows that orchestrate the build; the
Termux build scripts themselves are checked out from the Hermes repository at
build time.

## Build a package

1. Open the **Actions** tab and select **Hermes Termux ARM64 Release Build**.
2. Choose **Run workflow** and enter the Hermes release tag to build (defaults
   to `v1.0.2`).
3. When the workflow completes, download the `hermes-termux-deb-<tag>-arm64`
   artifact from that run.

The workflow runs on an ARM64 Ubuntu runner, stages the Termux runtime and
dependencies, builds the Python wheelhouse, and packages Hermes as a Termux
Debian package. The resulting package is intended for **ARM64 Android devices
running Termux**.

## Releases and artifacts

The workflow currently uploads build artifacts to the GitHub Actions run; it
**does not create or upload a GitHub Release**. The `.deb` artifact is retained
for 30 days. A separate full build-payload artifact is also uploaded for 10
days.

## Workflows

- [`hermes-termux-release.yml`](.github/workflows/hermes-termux-release.yml):
  manually builds a package from a selected Hermes tag.
- [`packaging.yml`](.github/workflows/packaging.yml): an older packaging flow
  using a pinned Hermes commit and a previously generated build artifact.
- [`arm64-test-2.yml`](.github/workflows/arm64-test-2.yml): exercises the
  ARM64 build environment and payload staging.