## CLI style

`grind` uses a model similar to some other tools like `brew`, `vagrant` and etc. 

```
grind SUBCMD [ACTION]
```

Where `SUBCMD` usually defines a set of actions for a theme, like `defs` which refers to actions that we can perform on definitions, or `update` which controls things related to an update.

`ACTION` roughly is something that we want to perform, example: `grind update run`. This means we want to *run the updates*.

### Flags

Sometimes we want to alter a way a command will run, this were *flags* appear. Like `grind run -f def/test`, which tells `grind` to run `def/test` using the *force* mode. When and how flags appear in commands usually has the form:

```
grind SUBCMD [FLAGS] [ACTION]
```

Although this is sort of common way to implement there's no hard rule here, eventually choosing between a `FLAG` or `ACTION`, or even `ACTION FLAGS` is possible.

### `SUBCMD` documentation

Documentation should be provided whenever is possible to do so. The recommendation is try to "guide" the user while not performing surprising executions. Meaning that `grind run` without a parameter shows the documentation, the same applies for `grind` with no `SUBCMD` and `grind update`. No execution is triggered from interactions before the user is shown some help. Example:

```
grind - lists available commands, it does trigger run
grind run - shows what a run needs to execute
grind update - shows what ACTIONS are available for an update
```

## `SUBCMD` and libraries load and execution

`grind` loads its `SUBCMD`s and libraries from the `grind.d` directory. Libraries differ from `SUBCMD`s by name, libraries have a prefix of `_`, example `_macos-defaults` is a library and `run` is a `SUBCMD`. Both are loaded by `grind` using the `source` function of bash and on demand.

When `grind SUBCMD` is run, `grind` will `source grind.d/SUBCMD` this brings every function and variables defined in `SUBCMD` to the current execution namespace.

### Execution of a `SUBCMD`

The way `source` works in bash it actually trigger the execution of the script loaded. We avoid executing anything by requiring an `ACTION` in the form of a `case` statement in the `SUBCMD` file. This is made obvious by this line in `grind`:

```bash
  . "${SUBCOMMANDS_DIR}/${SUBCOMMAND}" ${ACTION}
```

So a `SUBCMD` is loaded and given the optional action as a parameter. Inside the `SUBCMD` we handle the `ACTION` with a `case` statement. 