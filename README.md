<p align="center">
  <a href="https://github.com/sahil-ranpariya/treenv">
    <img src="https://raw.githubusercontent.com/sahil-ranpariya/treenv/main/docs/assets/banner.svg" alt="treenv: give every git worktree its own runtime" width="720">
  </a>
</p>

# Homebrew tap for treenv

This repository is the [Homebrew](https://brew.sh) tap for **[treenv](https://github.com/sahil-ranpariya/treenv)**, a command-line tool that gives every git worktree its own ports, `.env` files, Docker Compose project and installed dependencies, so several branches or AI coding agents can run side by side.

It exists only because Homebrew installs third-party formulas from a repository named `homebrew-<name>`. **The tool itself, its docs and its issue tracker live in [sahil-ranpariya/treenv](https://github.com/sahil-ranpariya/treenv).**

## Install

```sh
brew install sahil-ranpariya/tap/treenv
treenv --version
```

That taps this repository and installs the formula in one step. Works on macOS and Linux, on Intel and ARM.

## Update and uninstall

```sh
brew upgrade treenv                  # to the latest release
brew uninstall treenv
brew untap sahil-ranpariya/tap       # optional: forget this tap
```

## What's in here

| Path | What it is |
|---|---|
| `Formula/treenv.rb` | The formula: a download URL and SHA-256 checksum per platform, pointing at the [GitHub release](https://github.com/sahil-ranpariya/treenv/releases) archives. |

The formula is **generated and pushed by [GoReleaser](https://goreleaser.com) each time a treenv release is published**, so please don't edit it by hand: the next release overwrites it. Homebrew verifies each download against the pinned checksum before installing.

## Not using Homebrew?

```sh
npm install -g treenv
```

Or download a binary from the [releases page](https://github.com/sahil-ranpariya/treenv/releases). See the [treenv README](https://github.com/sahil-ranpariya/treenv#install) for every option.

## Issues

Problems installing or running treenv: [open an issue on treenv](https://github.com/sahil-ranpariya/treenv/issues). MIT licensed, like treenv.
