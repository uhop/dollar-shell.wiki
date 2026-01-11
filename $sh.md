<!-- markdownlint-disable-next-line first-line-heading -->

`$sh` is a set of helper functions to run shell-specific commands and/or use them in stream pipelines.
This function mirrors [`$`](./$) but runs the command with a shell.

# Usage

```js
import {$sh} from 'dollar-shell';
```

# Docs

The TypeScript declaration:

```ts
interface ShellImpl<R = string> extends Dollar<
  Promise<DollarResult>,
  ShellOptions
> {
  from: Dollar<ReadableStream<R>, ShellOptions>;
  to: Dollar<WritableStream<R>, ShellOptions>;
  through: Dollar<DuplexPair<R>, ShellOptions>;
  io: Dollar<DuplexPair<R>, ShellOptions>;
}

declare const $sh: ShellImpl;
```

The definition for `ShellOptions` can be found in [shell()](./shell). The definition for `Dollar`
can be found in [`$$`](./$$).

The rest is identical to [`$`](./$): `$sh`, `$sh.from`, `$sh.to` and `$sh.io`/`$sh.through`.

# Examples

You can run `$` examples with `$sh`. It'll be less efficient but it'll work. Generally, it should
be used for shell-specific tasks like running aliases or functions. Another possible use case is
to use shell pipes in the command.

This example runs `bash` function available only in the interactive mode:

```js
import {$sh} from 'dollar-shell';

// custom alias that prints `stdout` and runs an interactive shell
const $p = $sh({shellArgs: ['-ic'], stdout: 'inherit'});

const result = await $p`nvm ls`;
// prints to the console the result of the command

await $p`ls -l . | grep LICENSE | wc`;
// prints to the console the result of the command
```
