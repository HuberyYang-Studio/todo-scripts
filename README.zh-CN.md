<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="todo-scripts · HuberyYang Studio">
</picture>
</h1>

<p align="center">给现有项目配置提交信息校验和暂存文件检查。</p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong>　　<strong><a href="#配置步骤">配置</a></strong> · <a href="#参数">参数</a> · <a href="src/assets/demo.gif">演示</a></p>

<p align="center"><a href="https://www.npmjs.com/package/@huberyyang/todo-scripts"><img alt="npm · —" src="https://img.shields.io/npm/v/@huberyyang/todo-scripts"></a> <a href="./package.json"><img alt="Node · ^20.19.0 or &gt;=22.12.0" src="https://img.shields.io/badge/Node-%5E20.19.0%20or%20%3E%3D22.12.0-485366?style=flat"></a> <a href="https://github.com/HuberyYang-Studio/todo-scripts/actions/workflows/ci.yml"><img alt="CI · —" src="https://github.com/HuberyYang-Studio/todo-scripts/actions/workflows/ci.yml/badge.svg"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## 运行前先检查已有配置

先看 `package.json`、`.husky/` 和已有的 commitlint、lint-staged 配置，记下当前改动，方便区分初始化写入的内容。Node.js 版本范围为 `^20.19.0 || >=22.12.0`。

> 初始化可能安装依赖并执行 `git init`。中途失败时会撤销本轮文件改动，已安装的依赖和新初始化的 Git 仓库会保留。

## 配置步骤

单包项目在根目录执行下面两条命令。pnpm 多包项目请在工作区根目录把第一条换成 `pnpm add -wD @huberyyang/todo-scripts`。

```sh
pnpm add -D @huberyyang/todo-scripts
pnpm exec hubery commitlint-init
```

可以先看[终端演示](src/assets/demo.gif)，或执行 `pnpm exec hubery commitlint-init --help`。安装和初始化选用同一套包管理器即可。

| 工具 | 安装 | 执行 |
| --- | --- | --- |
| npm | `npm install -D @huberyyang/todo-scripts` | `npx hubery commitlint-init` |
| Yarn | `yarn add --dev @huberyyang/todo-scripts` | `yarn hubery commitlint-init` |
| Bun | `bun add --dev @huberyyang/todo-scripts` | `bunx hubery commitlint-init` |

多包项目在根目录安装。Yarn 增加 `-W`，npm 和 Bun 在这里无需额外的工作区参数。

## 参数

| 参数 | 作用 |
| --- | --- |
| `--linter=<eslint\|biome\|oxlint\|none>` | 直接指定检查工具或跳过 |
| `--czgit` | 配置 cz-git 和 `cz` 脚本 |
| `--clear` | 运行结束后卸载辅助工具 |
| `-h`, `--help` | 查看全局或子命令帮助 |
| `-v`, `--version` | 查看版本 |

未知选项会报错。未指定时，工具会检测 ESLint、Biome 和 Oxlint。都没找到时，交互终端会询问，CI 则跳过询问并给出警告。

## 会写哪些文件

- Husky 通过 `.husky/pre-commit` 检查暂存内容，通过 `.husky/commit-msg` 检查提交信息。已有命令保留，缺少的命令只追加一次。
- 先检查独立配置和 `package.json` 字段。已有配置就跳过对应生成步骤，缺少时按项目类型生成 `commitlint.config.ts` 或 `.js` 以及 `lint-staged.config.mjs`。检测到的检查工具还会修正生成文件的格式。
- `package.json` 增加执行 `commitlint --edit` 的脚本。省略 `--czgit` 会保留已有 Commitizen 设置。留意旧版 Husky v4 配置提示，Husky 9 不再读取这些文件。

## 验证结果

核对文件差异和两个钩子的内容。检查暂存文件时，工具可能自动修复代码。下次提交时按 [Conventional Commits](https://www.conventionalcommits.org/) 书写，例如 `fix: restore focus`。已配置 cz-git 时可用 `pnpm cz` 打开交互提示。

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
