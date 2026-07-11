# Release notes

This is the long-form release history for `dollar-shell`. The [README](https://github.com/uhop/dollar-shell#release-history) carries a short summary of the most memorable items per release; this page goes into the detail that doesn't fit there — internal changes, calibration notes, related wiki / repository changes, and credits.

## 1.3.0 (2026-07-11)

**New `capture` tag — run a command and collect its outputs as strings.** The one-call scripting and testing primitive (think shell backticks): `` await capture`git rev-parse HEAD` `` resolves to `{code, signal, killed, stdout, stderr}` with `stdout`/`stderr` collected as UTF-8 strings (both forced to `'pipe'`). The `input` option writes a string to the standard input and closes it. The `env` option is deliberately passed to `spawn()` unchanged — no merging with the parent environment (spread it yourself to extend). Available identically from `dollar-shell/node`. New wiki page: [capture](capture).

**New `withTempDir()` — scoped temporary directory.** The `mktemp -d` analog: creates a directory with `mkdtemp` under the OS temp dir, runs your (possibly async) function with its absolute path, and removes the directory recursively afterward — even when the function throws. The function's error always wins over a cleanup error; a cleanup failure surfaces only on success, so nothing leaks silently either way. Takes an optional `{prefix}` (default `'dsh-'`). Cross-runtime via `node:fs/promises`. New wiki page: [withTempDir](withTempDir).

**New `signal` spawn option — kill the subprocess on abort.** Every spawning function (`spawn()`, `$`, `$$`, `$sh`, `shell`, `capture`, and the `.from`/`.to`/`.io` tags) honors an `AbortSignal`: on abort the subprocess is killed (`kill()`) and its `killed` flag is set; an already-aborted signal kills the process right after it is spawned. Semantics are implemented once in the shared builder rather than delegated to the runtimes' native signal options, which behave differently on each runtime — so the behavior is uniform on Node, Bun, and Deno. Handy for test harnesses: pass a test timeout signal and children die with the test, no orphan processes.

**Internal.** Fleet-standards audit (retired AI-rules mirrors removed, wiki sidebar + [search](Home#search) added, license clause in CONTRIBUTING.md, named-export mirrors in the tag factories); dev dependencies swept to current, crossing the TypeScript 6→7 and `@types/node` 25→26 majors; the test suite grew from 69 tests / 187 asserts to 88 / 221.

## 1.2.1 (2026-06-01)

**Bugfix: `DSH_FORCE_NODE` (and the `dollar-shell/node` entry) change only the spawn mechanism.** In 1.2.0 the force-Node path swapped the _whole_ backend module, including the runtime-launch parameters (`currentExecPath`, `runFileArgs`, `cwd`). A forced child of Bun or Deno was therefore relaunched with Node's argument shape — e.g. `deno -A file` instead of `deno run -A file`, which Deno rejects with `error: V8 did not recognize flag '-A'`. The flag (and the `/node` entry) now override **only the spawn implementation** (`node:child_process`); `currentExecPath` / `runFileArgs` / `cwd` stay runtime-native, so the runtime that executes your scripts and how dollar-shell re-launches it are unchanged — a forced child of Bun/Deno is still `bun run …` / `deno run …`, never a bare `node`. The fix mirrors into both entries; `tests/test-force-node.js` now asserts the runtime-native launch shape. Docs were tightened to say "spawn mechanism only" across the README, `llms.txt` / `llms-full.txt`, [Cross-runtime notes](Cross-runtime-notes), and [Node streams](Node-streams).

**Dev-dependency bump.** `tape-six` 1.10.0 → 1.10.1.

## 1.2.0 (2026-06-01)

**New `dollar-shell/node` entry — the same API with Node streams.** `import … from 'dollar-shell/node'` gives the identical surface (`$`, `$$`, `$sh`, `shell`, helpers, `.from` / `.to` / `.through` / `.io`) but with **Node streams** instead of web streams: `stdin` is a `Writable`, `stdout` / `stderr` are `Readable`, and `asDuplex` / `.io` / `.through` return a Node **`Duplex`** — so a process drops straight into a `.pipe()` chain or `stream.pipeline()` with no Web↔Node adapter. It always uses the Node backend (its raw-streams variant, which skips `Readable/Writable.toWeb`), so on Bun and Deno it runs through their `node:child_process` compatibility layer. Implemented by extracting the shared `buildApi(backend)` builder into `src/build.js`, reused verbatim by both entries; types live in `src/node/index.d.ts`, which re-exports the stream-free half of `index.d.ts` and redefines only the stream-bearing types. New `./node` export. New wiki page: [Node streams](Node-streams).

**`DSH_FORCE_NODE` — force the Node backend on any runtime.** Set the `DSH_FORCE_NODE` environment variable (e.g. `DSH_FORCE_NODE=1`) to make Bun and Deno use the Node backend (still web streams) instead of their native one — handy to sidestep a runtime-specific quirk such as Bun intermittently dropping the final chunk of a child's piped Web-Stream output. Because spawned children inherit `process.env` by default, the variable forces the whole process tree; to force only the current process, set `globalThis.DSH_FORCE_NODE` before a dynamic `import()` (process-local, and on Deno it needs no `--allow-env`). The env read is permission-guarded on Deno so a plain import never prompts. Documented in the new "Forcing the Node backend" section of [Cross-runtime notes](Cross-runtime-notes).

**Fleet-convention housekeeping.** Tightened the `exports` map (the `.` entry is a bare path now that the `@ts-self-types` directive carries the types), trimmed the npm tarball to the consumer-facing set (`src`, `LICENSE`, `README.md`, `llms.txt`, `llms-full.txt` — authoring-side docs like `AGENTS.md` / `CLAUDE.md` / `CONTRIBUTING.md` no longer ship), added `engines.node: ">=22"`, and switched the doc / rules-file import examples to the all-named form. No runtime behavior change.

**Dev-dependency bumps.** `@types/bun` 1.3.13 → 1.3.14, `@types/deno` 2.5.0 → 2.7.0, `@types/node` 25.6.0 → 25.9.1, `tape-six` 1.9.0 → 1.10.0.

## 1.1.14 (2026-05-04)

**Fixed Bun `stdin` abort propagation.** Previously, calling `writer.abort(reason)` on a `stdin` `WritableStream` returned by `spawn(...)` on Bun would silently drop the abort signal — Bun's `FileSink` (the underlying `stdin` object on Bun) has no `.abort` method matching the Web Streams `UnderlyingSink` shape. The previous code also relied on an undocumented runtime `.close` alias of `FileSink.end()` for the graceful close path. This release replaces the direct `new WritableStream(fileSink)` construction with a small adapter that delegates to `FileSink`'s **documented** API only (`.write`, `.end`). Aborts now propagate: the child process sees EOF on its stdin and exits, and `await writer.closed` rejects with the original abort reason. Verified empirically across Node, Bun, and Deno — all three converge on identical observable behavior. See `tests/test-subprocess.js` § "spawn: stdin abort closes child cleanly" for the regression test.

**Added `js-check` tooling for `.js` source linting.** Two-tsconfig pattern: `tsconfig.json` stays strict for `.d.ts` validation; new `tsconfig.check.json` runs `checkJs` + `noUnusedLocals` + `noUnusedParameters` against `src/**/*.js`. The initial run surfaced one real bug — the Bun `FileSink` mismatch above — plus 21 noise items resolved with narrow JSDoc casts (zero runtime change). New `npm run js-check` script wired into CI as a step alongside `ts-check`. Cross-runtime ambient globals (`Deno`, `Bun`) are resolved by adding `@types/node`, `@types/bun`, and `@types/deno` to `devDependencies` and listing all three in `tsconfig.check.json`'s `types: [...]` array — they coexist with each other cleanly.

**Bun + Deno wired into CI across Linux, macOS, and Windows.** `.github/workflows/tests.yml` restructured into three parallel jobs (`test-node`, `test-bun`, `test-deno`) using [`oven-sh/setup-bun@v2`](https://github.com/oven-sh/setup-bun) and [`denoland/setup-deno@v2`](https://github.com/denoland/setup-deno). Each matrix has `fail-fast: false` so failures are reported per cell. All cells passed on the first run, including Windows-Bun and Windows-Deno (previously untested by anyone).

**Documented cross-runtime Web Streams parity.** New wiki page [Cross-runtime notes](Cross-runtime-notes) records what's identical across Node + Bun + Deno (`for await`, `getReader`, `pipeTo`, `pipeThrough`, `tee`, `cancel`, `Response(...).text()`, chunk shape `Uint8Array`/`ArrayBuffer`, `cancel` propagating to the child process within ~17ms) and the one currently-known divergence: `getReader({mode: 'byob'})` works only on Deno, because Node's `Readable.toWeb()` and Bun's `subprocess.stdout` produce regular (non-byte) `ReadableStream`s. The page is dated so future readers know how stale the finding is — runtime Web Streams support is actively progressing in all three.

**Dev-dependency bumps.** `typescript` 5.9.3 → 6.0.3, `tape-six` 1.7.12 → 1.9.0, `prettier` 3.8.1 → 3.8.3. New devDeps: `@types/node@^25.6.0`, `@types/bun@^1.3.13`, `@types/deno@^2.5.0` (all required for `js-check` to resolve cross-runtime types).

## Earlier releases

These are reproduced from the README at the time of writing — the long-form convention starts with 1.1.14.

- 1.1.13 (2026-03-15) — _Updated dev dependencies._
- 1.1.12 (2026-03-08) — _Consolidated TypeScript tests into `tests/`, removed `ts-check/`, added CJS test, improved test coverage and documentation._
- 1.1.11 (2026-03-04) — _Updated dev dependencies._
- 1.1.10 (2026-02-27) — _Fixed a bug with options chaining for attached functions, fixed Bun spawn on invalid commands, Windows-compatible tests, updated dev dependencies._
- 1.1.9 (2026-02-19) — _Updated dev dependencies, cleaned up docs, added info for AI agents._
- 1.1.8 (2026-02-07) — _Updated dev dependencies._
- 1.1.7 (2026-01-27) — _Updated dev dependencies._
- 1.1.6 (2026-01-27) — _Updated dev dependencies._
- 1.1.5 (2026-01-24) — _Updated dev dependencies._
- 1.1.4 (2026-01-24) — _Updated dev dependencies._
- 1.1.3 (2026-01-23) — _Updated dev dependencies._
- 1.1.2 (2026-01-23) — _Updated dev dependencies._
- 1.1.1 (2026-01-19) — _Updated dev dependencies._
- 1.1.0 — _Added `asDuplex` to the sub-process object._
- 1.0.5 (2024-09-25) — _Updated dev dependencies._
- 1.0.4 (2024-09-23) — _Fixed `raw()` for spawn commands._
- 1.0.3 (2024-09-06) — _Added TSDoc comments, improved docs, fixed typos, added the missing copying of properties._
- 1.0.2 (2024-09-05) — _Technical release: fixed references in the package file._
- 1.0.1 (2024-09-05) — _Technical release: more tests, better documentation._
- 1.0.0 (2024-09-05) — _The initial release._
