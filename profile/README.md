# ExoKomodo

[![Org Validation](https://github.com/exokomodo/workspace/actions/workflows/org-validate.yml/badge.svg?branch=main)](https://github.com/exokomodo/workspace/actions/workflows/org-validate.yml)

ExoKomodo is an organization for friends building and maintaining free and open-source software (FOSS) for the public domain, with no interest in monetizing it.

As LLMs continue to erode the traditional SaaS model, ExoKomodo exists as a public-domain bastion of code to replace proprietary services and software with **web apps** and **native desktop apps**—alongside the programming languages, engines, developer tools, and foundational libraries that power them.

## Public-Domain Licensing Policy

Everything ExoKomodo creates is dedicated to the public domain with zero attribution barriers:

- **All code → [`MIT-0`](https://spdx.org/licenses/MIT-0.html) (`MIT No Attribution`, `Copyright 2026 ExoKomodo`)**
  Every source file, script, template, library, web app, and native desktop app we produce is licensed under `MIT-0`.
- **All non-code material & data → [`CC0-1.0`](https://creativecommons.org/publicdomain/zero/1.0/) (`Creative Commons Zero v1.0 Universal`)**
  All documentation, writing, datasets, media, and transcriptions of documents we produce are dedicated to the public domain under `CC0-1.0`.

*(Third-party vendored dependencies retain their upstream license terms where explicitly noted.)*

Daily cross-org compliance checks—verifying licenses, copyright ownership, `CODEOWNERS`, and repository governance across the newest commit of every active repository—run automatically in [`exokomodo/workspace`](https://github.com/exokomodo/workspace).

## Governance

- **Code Owners & Repository Admins:** `@exokomodo/admins` is configured as the `CODEOWNERS` team and granted repository `Admin` permissions across all active repositories.
- **Meta-Planning & Pre-Planning:** Cross-project proposals, architectural designs, and decisions live in [`exokomodo/workspace`](https://github.com/exokomodo/workspace), while individual implementation tasks live on each repository's own issue board.

## Main Focus

- [Autobutler](https://github.com/autobutler-org/autobutler) — De-Googling Startup

## Core Projects

- [`workspace`](https://github.com/exokomodo/workspace) — Config-driven Python org repository manager (`workspace.toml`), AI agent workspace, meta-planning & design hub, and daily cross-org compliance validator (replaces legacy git submodules)
- [`summa`](https://github.com/exokomodo/summa) — Zero-dependency C23 standard library monorepo (`dron`, `spirv`, `scheme`) + unified `komodo` SDL3 GPU game engine, `bred` graphical mini-Emacs, and `daybreak` C23 compiler
- [`rhema`](https://github.com/exokomodo/rhema) — Composable zero-Quicklisp Common Lisp library for stratified Datalog, rollback transactions, DRON persistence, Obsidian vault import/export, [`clython`](https://github.com/exokomodo/clython) bridging, and stdio MCP
- [`clython`](https://github.com/exokomodo/clython) — Python 3.12 interpreter implemented in Common Lisp
- [`arcade`](https://github.com/exokomodo/arcade) — Playable games showcase (`rogue-type` LÖVE2D roguelite and `komodo-demo` Star Dodger Scheme cartridge)
- [`skills`](https://github.com/exokomodo/skills) — Reusable AI agent skills and plugins (`cuj-design`, `source-signal-audio`, `audio-documentary`, `ralph`)
- [`templates`](https://github.com/exokomodo/templates) — Unified multi-language project templates (`c`, `cpp`, `golang`, `lua`, `python`, `rust`, `typescript`)
- [`spigot`](https://github.com/exokomodo/spigot) — Self-hosted RSS manager & publisher
- [`exokomodo.com`](https://github.com/exokomodo/exokomodo.com) — Website (`.NET 10` Blazor WebAssembly + custom C# P5 wrapper)

---

## License

This organization profile repository contains non-code documentation dedicated to the public domain by ExoKomodo (2026) under [CC0 1.0 Universal](../LICENSE).
