<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="todo-scripts · HuberyYang Studio">
</picture>
</h1>

<p align="center">Set up commit message checks and run a linter on staged files.</p>

<p align="center"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>　　<strong><a href="#setup">Setup</a></strong> · <a href="#options">Options</a> · <a href="src/assets/demo.gif">Demo</a></p>

<p align="center"><a href="https://www.npmjs.com/package/@huberyyang/todo-scripts"><img alt="npm · —" src="https://img.shields.io/npm/v/@huberyyang/todo-scripts"></a> <a href="./package.json"><img alt="Node · ^20.19.0 or &gt;=22.12.0" src="https://img.shields.io/badge/Node-%5E20.19.0%20or%20%3E%3D22.12.0-485366?style=flat"></a> <a href="https://github.com/HuberyYang-Studio/todo-scripts/actions/workflows/ci.yml"><img alt="CI · —" src="https://github.com/HuberyYang-Studio/todo-scripts/actions/workflows/ci.yml/badge.svg"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## Before you run the initializer

Look at `package.json`, `.husky/` and any commitlint or lint-staged configuration. Start from a known working tree so you can tell what changed. Use Node.js `^20.19.0 || >=22.12.0`.

> The initializer can install dependencies and run `git init`. Its rollback covers file edits, but leaves those two operations in place.

## Setup

For a single package, run the following commands in its root. For a pnpm workspace, use `pnpm add -wD @huberyyang/todo-scripts` at the workspace root instead of the first command.

```sh
pnpm add -D @huberyyang/todo-scripts
pnpm exec hubery commitlint-init
```

[Watch the terminal demo](src/assets/demo.gif) or run `pnpm exec hubery commitlint-init --help` first. Pick one package manager for the whole setup.

| Tool | Install | Run |
| --- | --- | --- |
| npm | `npm install -D @huberyyang/todo-scripts` | `npx hubery commitlint-init` |
| Yarn | `yarn add --dev @huberyyang/todo-scripts` | `yarn hubery commitlint-init` |
| Bun | `bun add --dev @huberyyang/todo-scripts` | `bunx hubery commitlint-init` |

Run workspace installs at the root. Yarn uses `-W` for the root install. npm and Bun need no extra workspace flag here.

## Options

| Flag | Effect |
| --- | --- |
| `--linter=<eslint\|biome\|oxlint\|none>` | Choose a linter or skip it |
| `--czgit` | Add cz-git and the `cz` script |
| `--clear` | Uninstall the helper after it runs |
| `-h`, `--help` | Print global or command help |
| `-v`, `--version` | Print the version |

Unknown options fail. Without an explicit linter, the CLI looks for ESLint, Biome or Oxlint. If none is available, an interactive shell prompts you. CI skips the prompt and prints a warning.

## What changes

- Husky runs lint-staged from `.husky/pre-commit` and checks the message from `.husky/commit-msg`. Existing hook commands stay in place. Missing commands are appended once.
- The initializer checks config files and `package.json` fields first. When needed, it generates `commitlint.config.ts` or `.js` and `lint-staged.config.mjs`. A detected linter may fix the generated files.
- `package.json` gains the `commitlint --edit` script. Omitting `--czgit` preserves an existing Commitizen setup. Check any warning about old Husky v4 configuration, which Husky 9 ignores.

## Check the result

Review the diff and the installed hooks. A staged file may change during linting. When you next commit, use a [Conventional Commit](https://www.conventionalcommits.org/) such as `fix: restore focus`. With cz-git configured, `pnpm cz` opens the interactive prompt.

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
