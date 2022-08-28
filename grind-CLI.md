## Conf

Current configuration for `grind`.

### `grind conf show`

Inspect which configurations values `grind` will use.

```
$ grind conf show
grind configurations:
MY_GRIND_DEF_DIR=/Users/mvaltas/Projects/grind-defs
GRIND_CONF_DIR=/Users/mvaltas/Projects/grind/conf
GRIND_CONF_FILE=/Users/mvaltas/Projects/grind/conf/grind.conf
GRIND_DEF_DIR=/Users/mvaltas/Projects/grind-defs
GRIND_MACHINE_NAME=mvaltas
```

## Defs

Inspect definitions in `GRIND_DEF_DIR`

### `grind defs list`

List all definitions in `GRIND_DEF_DIR` directory.

```
$ grind defs list
>>>bootstrap/macos<<<
>>>global/java<<<
>>>global/mas<<<
>>>global/maths<<<
>>>global/osx_preferences<<<
>>>global/ruby<<<
>>>global/shell<<<
>>>global/utilities<<<
>>>global/vim<<<
>>>machines/mvaltas/tomcat<<<
>>>machines/mvaltas/vagrant<<<
```

### `grind defs show DEF`

Shows the content of a definiton.

```
$ grind defs show singles/test
# vim: ft=sh

use "appdmg"

appdmg "Transmission" "https://github.com/transmission/transmission-releases/raw/master/Transmission-2.92.dmg"
```

### `grind defs update`

Will run `git pull --ff-only` inside an external definitions directory. It is a shortcut to update your definitions when you store it outside of `grind's` directory.

```
$ grind defs update
Updating /Users/mvaltas/Projects/grind-defs...
Already up-to-date.
```

### `grind defs find TERM`

When the number of definitions grows it starts to get hard to find where a command was defined. `grind defs find` will search for TERM in all definitions listing the occurrences and where they were found. TERM can also be a regular expression for more advanced searching. Example:

```
$ grind defs find UserShell
Searching for 'UserShell' in definitions directory: /Users/myuser/grind-defs
global/shell:do_run "dscl . -create ${HOME} UserShell ${HOMEBREW_BASH}"
global/shell: unless "dscl . -read ${HOME} UserShell | grep -q '${HOMEBREW_BASH}' 2> /dev/null "
```

### `grind defs link DEF`

This will create a symbolic link from DEF to the machine definitions. Let's say your machine is called 'bigblue' and you want to enable a definition from `singles/thisdefinition`. 

```
grind defs link singles/thisdefinition
```

This command will create a link from `singles/thisdefinition` to `machines/bigblue/thisdefinition`, and from now on `thisdefinition`  will run when you run `grind` in your machine.

### `grind defs unlink DEF`

This undoes what `grind defs link` did, it removes the link for `DEF` from your machine definition directory. `defs unlink` will not remove a file or a directory, only symbolic links.

## Run

Execute a single definition.

### `grind run [--dry|-d|--force|-f]  DEF`

Where `DEF` is the definition, for example `global/utilities`. `--dry|-d` will enable the *dry-run* mode and `--force|-f` will enable the *force* mode.

```
$ grind run singles/tomcat
>>>singles/tomcat<<<
do_run: brew install homebrew/versions/tomcat7
        unless: brew list --versions tomcat7 &> /dev/null
[SKIP]
```

## Update

Run the update mode, which is to run all definitions for the current machine.

### `grind update run`

Runs all definitions for the current machine.

### `grind update dry`

Runs all definitions for the current machine in *dry-run* mode.

### `grind update force`

Runs all definitions for the current machine in *force* mode.

### `grind update list`

List all definitions for the current machine.

### `grind update check`

This utility runs a regular `grind update run` and uses the collected
information to check which software is installed in the machine but
was not listed in the definitions. It is mostly a helper function
to address cases where we install software but forget to use `grind`
for it.