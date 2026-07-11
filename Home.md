<!-- markdownlint-disable single-title -->

# dollar-shell

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/dollar-shell.svg
[npm-url]: https://npmjs.org/package/dollar-shell
[node-ci-img]: https://github.com/uhop/dollar-shell/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/dollar-shell/actions/workflows/tests.yml

# About

The `dollar-shell` is a micro-library for running shell commands and using them in streams with ease in Node, Deno, Bun. It is a tiny, simple, no dependency package with TypeScript typings.

All streams are created using [web streams](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API). See [Cross-runtime notes](./Cross-runtime-notes) for the small ways Node, Bun, and Deno differ in practice.

The `dollar-shell` package can be used together with [stream-chain](https://npmjs.org/package/stream-chain)
and [stream-json](https://npmjs.org/package/stream-json) to create efficient pipelines.

# Installation

```bash
npm i --save dollar-shell
```

# Usage

```js
import {$, $sh} from 'dollar-shell';
```

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/dollar-shell)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fdollar-shell&type=wikis).

# Documentation

The package exports the following names:

- [`$`](./$) &mdash; spawns a process using a template string. It includes the following helpers, which all spawn a process using a template string:
  - `$.from` &mdash; returns its `stdout` as a source stream.
  - `$.to` &mdash; returns its `stdin` as a sink stream.
  - `$.io` AKA `$.through` &mdash; returns a readable/writeable pair, which can be used as a transformation step in a pipeline.
- [`$sh`](./$sh) &mdash; spawns a shell process using a template string. It includes the following helpers, which all spawn a shell process using a template string:
  - `$sh.from` &mdash; returns its `stdout` as a source stream.
  - `$sh.to` &mdash; returns its `stdin` as a sink stream.
  - `$sh.io` AKA `$sh.through` &mdash; returns a readable/writeable pair, which can be used as a transformation step in a pipeline.
- [spawn()](./spawn) &mdash; spawns a process with advanced ways to configure and control it.
- [`$$`](./$$) &mdash; spawns a process using a template string based on `spawn()`.
- [shell](./shell) AKA `sh` &mdash; a helper to spawn a shell command using a template string.
- [capture](./capture) &mdash; spawns a process using a template string and collects its `stdout`/`stderr` as strings along with the exit status &mdash; the one-call scripting and testing primitive.
- [withTempDir()](./withTempDir) &mdash; runs a function with a scoped temporary directory that is removed afterward, even on errors &mdash; the `mktemp -d` analog.
- Various internal utilities:
  - Template string helpers:
    - [raw()](./Utilities#rawvalue)
    - [winCmdEscape()](./Utilities#wincmdescapevalue)
  - Platform detection:
    - [isWindows](./Utilities#iswindows)
  - `spawn()` and shell helpers:
    - [cwd()](./Utilities#cwd)
    - [currentExecPath()](./Utilities#currentexecpath)
    - [runFileArgs](./Utilities#runfileargs)
    - [shellEscape()](./Utilities#shellescapevalue-options)
    - [currentShellPath()](./Utilities#currentshellpath)
  - Shell command builders:
    - [buildShellCommand()](./Utilities#buildshellcommandshell-args-command)

`$` is used as the default export.

For **Node streams** instead of web streams, import from [`dollar-shell/node`](./Node-streams) — the same API with Node `Readable`/`Writable` on `stdin`/`stdout`/`stderr`.

See [Release notes](./Release-notes) for the version history.

# For AI Agents

This package includes files to help AI coding agents and LLMs find, understand, and use it:

- [AGENTS.md](https://github.com/uhop/dollar-shell/blob/main/AGENTS.md): Project conventions, architecture, commands, and coding guidelines
- [CLAUDE.md](https://github.com/uhop/dollar-shell/blob/main/CLAUDE.md): Claude Code instructions (redirects to AGENTS.md)
- [CONTRIBUTING.md](https://github.com/uhop/dollar-shell/blob/main/CONTRIBUTING.md): Contribution guidelines for humans and AI agents
- [llms.txt](https://github.com/uhop/dollar-shell/blob/main/llms.txt): Concise overview following the [llms.txt standard](https://llmstxt.org/)
- [llms-full.txt](https://github.com/uhop/dollar-shell/blob/main/llms-full.txt): Self-contained complete API reference

`llms.txt` and `llms-full.txt` ship inside the npm package so AI tools can read them straight from `node_modules`. `AGENTS.md` and `CLAUDE.md` are authoring-side docs kept in the repository.
