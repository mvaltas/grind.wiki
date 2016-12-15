`grind` script is a `devcli` CLI (https://github.com/mavcunha/devcli)

`grind` itself is quite simple it has knowledge on how to load and execute commands, show documentations and some general purpose functions. It is more important to understand some conventions around the subcommands definitions than actually understand the `grind` script itself.

## Command Line Interface (CLI)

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

A `SUBCMD` is loaded and given the optional action as a parameter. Inside the `SUBCMD` we handle the `ACTION` with a `case` statement. In fact anything after the `SUBCMD` is passed as an `ACTION`, like: `grind defs show defs/test` will call `defs` and `$1` will be `show` and `$2` will be `defs/test`.

Using a `case` statement with `*` clause will cause the `SUBCMD` to be available for immediate execution. Note in `grind run defs/test` that `defs/test` is not an `ACTION` but a parameter for `run`, in this case `run` has no `ACTION` only parameters. In contrast,  `grind update run` we have `SUBCMD` is `update` and `ACTION` is `run`.

The choices around `ACTIONS` and `SUBCMD` are made to provide what is thought to be "intuitive" or "practical" for a CLI. This structure is flexible but has it's limitations, like a `FLAG` can't be present before a `SUBCMD` doing so will cause `grind` to search for the `FLAG` as it was a `SUBCMD`, example:

```
$ GRIND_DEBUG=true grind --force run
debug: check if grind is on PATH
debug: user configurations from: /Users/mvaltas/Projects/grind/conf/grind.conf
debug: got argument '--force'
debug: arguments '--force run'
debug: checking if '/Users/mvaltas/Projects/grind/grind.d/--force' exists
'--force' not found
```

The upside is that `FLAGS` are isolated between `grind`, `SUBCMD` and `ACTION` allowing the same flag be used in different contexts.

## A short `SUBCMD`

A `SUBCMD` has to provide at least two things, its documentation and some behavior. The convention for the documentation uses two bash variables `SUBCOMMAND_DESC` and `SUBCOMMAND_HELP`. Here's a hello world `SUBCMD`:

```bash
SUBCOMMAND_DESC="Hello World"
SUBCOMMAND_HELP=$(cat <<EOH
Usage ${MAIN_COMMAND} ${SUBCOMMAND}

hello NAME     Will say 'Hello, NAME!' if NAME is omitted
               'Hello World!' will be printed on screen.
EOH
)

case ${1} in
  hello)
    name=${2:-World}
    echo "Hello ${name}!"
  ;;
esac
```

Saving this file in `grind.d/greet` will instantly make the `SUBCMD` available, like:

```
$ grind

Subcommands available ('grind SUBCOMMAND' for usage):

  bootstrap:		Bootstrap machine
  conf:			Grind's configuration
  defs:			Inspect definitions
  greet:		Hello World
  run:			Run an arbitrary definition
  update:		Update machine commands
```

And we can invoke as:

```
# without a name parameter
$ grind greet hello
Hello World!
# with a name parameter
$ grind greet hello Marco
Hello Marco!
```

As you probably guessed `SUBCOMMAND_DESC` is used by `grind` to output a short description of the `SUBCMD` and `SUBCOMMAND_HELP` is a more detailed help, in our example:

```
$ grind greet

Showing 'grind greet' available actions

Usage grind greet

hello NAME     Will say 'Hello, NAME!' if NAME is omitted
               'Hello World!' will be printed on screen.
```

This is all you need for creating `SUBCMD`s in general.

## `grind`s core

These are internal details of `grind` as a general CLI, some global variables and functions available for any `SUBCMD`.

### Global Variables

These are defined inside `grind` and will be on any definition namespace, be careful to avoid conflicts and/or overwriting them.

#### `${MAIN_COMMAND}`

This is the name of script itself, for `grind` is just "grind", renaming the file will cause this to change and any reference to it too. 

#### `${ROOT_DIR}`

Is defined as the directory where the `grind` script is, for example, if `/home/myuser/grind` is the path to `grind` then `/home/myuser` is `${ROOT_DIR}`.

#### `${SUBCOMMANDS_DIR}`

Points to the `grind.d` directory.

### Global Functions

These are available for any API and definition. Its uses should be on API's but definitions also inherit these.

#### `log`

This function should be used, extensively, for providing debug messages, its output will be visible if `GRIND_DEBUG=true` is defined. `SUBCMD` should use it to notify details of execution and messages for troubleshooting.

#### `in_cyan` and other colors

These are the colors available for different kinds of outputs from `grind`. Note, these do not add a linebreak after the output so you should to yourself, like `in_cyan "This is a message\n"`.

```bash
function in_red()     { _color 1 "${1}"; } # use for failures
function in_green()   { _color 2 "${1}"; } # use for successes
function in_yellow()  { _color 3 "${1}"; } # use for warnings / attention
function in_magenta() { _color 5 "${1}"; } # use for debug messages
function in_cyan()    { _color 6 "${1}"; } # use for main actions / progress
```

#### `error`

This is a shortcut for stopping the execution on errors, it will print "ERROR: MSG" where `MSG` is the argument given to the function and then it will `exit 1`. 

#### `warn`

Will print in yellow `WARN: MSG` where `MSG` is the argument given to the function.

#### `use`

It's the prefered way to load a library. It will `source` the file prefixing with `_` from the `SUBCOMMANDS_DIR` and log.

```bash
use "somelibrary"
```

Will cause `grind` to `source grind.d/_somelibrary` 

### `_environment`

This is a "special" library that `grind` will load by default if the library exists. It aims to provide some more functions and global variables for all execution environment and to avoid defining everything inside the `grind` script itself.
