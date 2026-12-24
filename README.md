<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light.webp">
  <img src=".github/readme/banner-dark.webp" alt="Sillage: An SD card cleaner for the Nintendo Switch" width="760">
</picture>

</div>

# Sillage

A Nintendo Switch homebrew that cleans the console's SD card. It scans the card, lists what it would remove and the space that frees, then moves it to a quarantine from which it can be restored. Nothing is deleted before you have seen it.

The first version covers what homebrew and custom firmware leave behind: old folders, caches, orphaned files. Other areas of the card come later, each with its own rules, previewed and quarantined the same way.

[![status: coming soon](https://img.shields.io/badge/status-coming%20soon-orange)](README.md)
[![license: GPLv3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)

> [!WARNING]
> **Coming soon.** This repository has no code yet, and there is nothing to install.

## Layout

| Folder | Content |
|---|---|
| [`rules/`](rules/) | The cleanup rules, one file per homebrew. Empty for now |
| [`branding/`](branding/), [`images/`](images/) | The mark and the icon |

## How it's made

[![Human-led, AI-assisted](https://raw.githubusercontent.com/boreale-labs/boreale/main/branding/badge-ai.svg)](https://boreale.dev/how/?utm_source=github&utm_medium=readme)

Sillage is built by [JigSawFr](https://github.com/JigSawFr), a full-stack
engineer who has shipped production software for years, with AI coding
assistants as part of the toolbox.

- **I decide**: architecture, scope, what ships and what doesn't.
- **AI helps write**: first drafts of code and tests, docs, and the translations.
- **I review everything**: every change is read, tested (on a real console when it touches
  the console) and signed before it reaches `main`.

Nothing in the app calls an AI service. More on [boreale.dev](https://boreale.dev/how/?utm_source=github&utm_medium=readme).

## License and credits

GPLv3, see [`LICENSE`](LICENSE). Maintained by [JigSawFr](https://github.com/JigSawFr), part of [Boréale](https://boreale.dev/?utm_source=github&utm_medium=readme).

Sillage is not affiliated with or endorsed by Nintendo. Nintendo Switch is a trademark of Nintendo.
