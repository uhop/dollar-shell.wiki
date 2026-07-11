<!-- markdownlint-disable-next-line first-line-heading -->

`withTempDir()` runs a function with a freshly created temporary directory and removes the
directory afterward (recursively), even when the function throws &mdash; the `mktemp -d` analog.
It pairs naturally with the `cwd` spawn option: run commands inside a scratch directory that
cleans itself up.

# Usage

```js
import {withTempDir, $} from 'dollar-shell';

const result = await withTempDir(async dir => {
  await $({cwd: dir})`tar xf ${archive}`;
  // ... work inside dir ...
  return summary;
}); // dir is gone here
```

# Docs

The TypeScript declaration:

```ts
interface TempDirOptions {
  prefix?: string;
}

declare function withTempDir<T>(
  fn: (dir: string) => T | Promise<T>,
  options?: TempDirOptions
): Promise<T>;
```

Arguments:

- `fn` &mdash; a (possibly async) function that receives the absolute path of the directory.
  Its result becomes the result of `withTempDir()`.
- `options` &mdash; an optional object:
  - `prefix` &mdash; the prefix of the directory name. Defaults to `'dsh-'`.

Behavior:

- The directory is created with `mkdtemp` under the OS temporary directory.
- Cleanup is guaranteed: the directory is removed recursively in a `finally` block.
  When `fn` throws, its error propagates (a cleanup failure never masks it); when `fn`
  succeeds but cleanup fails, the cleanup error surfaces.
- Cross-runtime: implemented with `node:fs/promises`, which works on Node, Bun, and Deno
  (on Deno, creating the directory requires read/write permission for the temp dir at call
  time, not at import time).

# Examples

```js
import {withTempDir} from 'dollar-shell';

// the result of fn propagates
const n = await withTempDir(async dir => 42); // 42

// errors propagate, the directory is still removed
try {
  await withTempDir(dir => {
    throw new Error('boom');
  });
} catch (error) {
  // error.message === 'boom'
}

// custom prefix
await withTempDir(
  dir => {
    /* .../dsh-build-XXXXXX */
  },
  {prefix: 'dsh-build-'}
);
```
