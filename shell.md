<!-- markdownlint-disable-next-line first-line-heading -->

`shell` AKA `sh` is similar to [`$$`](./$$) but it executes the command in the shell.

# Usage

```js
import {shell} from 'dollar-shell';
```

# Docs

The TypeScript declaration:

```ts
interface ShellOptions extends SpawnOptions {
  shellPath?: string;
  shellArgs?: string[];
}

declare const shell: Dollar<Subprocess, ShellOptions>;
declare const sh = shell;
```

The definition for `SpawnOptions` can be found in [spawn()](./spawn). The definition for `Dollar`
can be found in [`$`](./$).

`shell` AKA `sh` takes an options object that extends the spawn options (see [spawn()](./spawn)) with the following properties:

- `shellPath` &mdash; the path to the shell.
  - On Unix-like systems it defaults to the value of
    the `SHELL` environment variable if specified. Otherwise it is `'/bin/sh'` or `'/system/bin/sh'` on Android.
  - On Windows it defaults to the value of the `ComSpec` environment variable if specified.
    Otherwise it is `cmd.exe`.
- `shellArgs` &mdash; an array of strings that are passed to the shell as arguments.
  - On Unix-like systems it defaults to `['-c']`.
  - On Windows it defaults to `['/d', '/s', '/c']` for `cmd.exe`
    or `['-c']` for `pwsh.exe` or `powershell.exe`.

It returns a `Subprocess` object as defined by [spawn()](./spawn).

# Examples

You can run `$$` examples with `shell`. It'll be less efficient but it'll work. Generally, it should
be used for shell-specific tasks like running aliases or functions. Another possible use case is
to use shell pipes in the command.

```js
import {sh} from 'dollar-shell';

const sp = sh`sleep 5`;

await new Promise(resolve => setTimeout(resolve, 1000));
sp.kill();
await sp.exited;

sp.finished === true;
sp.killed === true;

await $sh({stdout: 'inherit'})`echo hello; sleep 3; echo world`;
```
