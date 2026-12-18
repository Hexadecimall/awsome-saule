# Awesome Saule

A community-maintained list of libraries, native packages, tools, and projects for [Saule](https://github.com/lauriszz123/saule), a statically typed scripting language inspired by Lua. This is a discovery list, not an official registry.

## Contents

- [Getting started](#getting-started)
- [Packages](#packages)
- [Editor support](#editor-support)
- [Examples and applications](#examples-and-applications)
- [Contributing](#contributing)

## Getting started

- [Saule website](https://lauriszz123.github.io/saule/) — installation, guides, and the playground.
- [Language guide](https://github.com/lauriszz123/saule/blob/main/LANGUAGE.md) — syntax, types, modules, and packages.
- [Standard library reference](https://github.com/lauriszz123/saule/blob/main/DOCS.md) — built-in APIs.
- [Saule releases](https://github.com/lauriszz123/saule/releases) — toolchain downloads and release notes. Use `saule upgrade` to update an existing installation.
- [Automatic update notices (#159)](https://github.com/lauriszz123/saule/issues/159) — proposed once-per-release notices; track the issue for availability.

## Packages

Run `saule install <owner>@<repo>:<ref>` from a Saule project. For example, this tracks the `main` branch of the logging library:

```sh
saule install lauriszz123@saule-log:main
```

Prefer a release tag when one exists and commit `saule.lock` to record the exact resolved revision. Check each package README for platform support and prerequisites; the entries below were checked against their repositories, not installed locally.

### Source libraries

| Package | What it does | Setup note |
| --- | --- | --- |
| [JSON](https://github.com/lauriszz123/saule-json) | Parse and write JSON, with typed values and readers that return fallbacks. | Import name: `json`; requires Saule 26.32 or later. |
| [Log](https://github.com/lauriszz123/saule-log) | Logging for Saule programs. | Import name: `log`. |
| [UIKit](https://github.com/lauriszz123/saule-uikit) | Declarative, SwiftUI-inspired view toolkit. | Import name: `uikit`; see its README for setup. |
| [numsol](https://github.com/lauriszz123/saule-numsol) | NumPy-style n-dimensional arrays in Saule. | Import name: `numsol`. |
| [Zenith](https://github.com/lauriszz123/saule-zenith) | Define-by-run automatic differentiation and neural networks over numsol arrays. | Its current config references a sibling checkout of numsol; follow upstream setup instructions. |

### Native packages

| Package | What it does | Setup note |
| --- | --- | --- |
| [Shine2D](https://github.com/lauriszz123/saule-shine) | LÖVE-inspired 2D engine for windowing, graphics, input, and audio. | Native package; see upstream build and installation instructions. |
| [Accel](https://github.com/lauriszz123/saule-accel) | Accelerated array and neural-network kernels behind numsol. | Native package; upstream build instructions use a neighboring Saule SDK checkout. |

## Editor support

- [VS Code extension](https://github.com/lauriszz123/saule-vscode) — syntax highlighting and a Saule language client.
- [JetBrains plugin](https://github.com/lauriszz123/saule-intellij) — highlighting, language-server integration, project scaffolding, and run configurations.
- [Neovim plugin](https://github.com/lauriszz123/saule-nvim) — syntax, indentation, and language-server setup.

## Examples and applications

- [Saule examples](https://github.com/lauriszz123/saule-examples) — sample projects to learn from.
- [Saule Maker](https://github.com/lauriszz123/saule-gamemaker) — a GameMaker 8-style game maker built with UIKit and Shine2D.
- [Saule Linux](https://github.com/lauriszz123/saule-linux) — a minimal Linux distribution that boots into a Saule program.
- [Saule WM](https://github.com/lauriszz123/saule-wm) — the Saule Linux display server and window manager.
- [Saule Linux apps](https://github.com/lauriszz123/saule-linux-apps) — applications shipped with Saule Linux.

## Contributing

Know a useful Saule project? [Open an issue](https://github.com/Hexadecimall/awsome-saule/issues/new) or submit a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for what to include.
