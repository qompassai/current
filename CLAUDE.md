# CLAUDE.md — current

`AGENTS.md` in this repository is the primary instruction file. Read it first and follow it; this file only adds Claude Code notes.

## What this repo is

Qompass AI Current — "Your self hosted AI runner". The Nix flake describes it as the Qompass custom GitHub Actions runner: the tree holds `runner/`, `src/`, `scripts/`, `docs/` (including ADRs under `docs/adrs`, plus design and start/contribute material), a `.devcontainer/`, Husky hooks (`.husky/`), and a `releaseVersion` file. The README's quick start points at the qompassai/dotfiles quickstart script, so runner setup and the dotfiles setup are linked — read that script before recommending it be run.

## Claude Code notes

- The flake (`flake.nix`, nixpkgs nixos-unstable with flake-utils) provides the development shell for the runner environment; use it for reproducible tooling rather than assuming host packages.
- Check `docs/adrs` before proposing structural changes to the runner — prior decisions are recorded there.
- Note the tension in the repo's own records: `.ai/memory/current.md` carries the generic hygiene-programme mirror text, while the README and flake describe an actively structured runner project. Trust the README, flake, and `docs/` for what the repo does, and flag the stale memory text to the Owner rather than silently acting on either version.
- Licence is Apache-2.0: keep `LICENSE` byte-identical to the canonical text except the filled copyright line.
- Do not push code changes without the Owner's explicit direction.
