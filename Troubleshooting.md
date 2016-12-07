## Turning on debugging messages

To enable debug messages in `grind` you need to define the `GRIND_DEBUG` variable. 

```bash
GRIND_DEBUG=true grind update run
```

This will produce messages with the prefix `debug:` in magenta. Example:

```
debug: check if grind is on PATH
debug: user configurations from: /Users/mvaltas/Projects/grind/conf/grind.conf
debug: got argument 'update'
debug: arguments 'update run'
debug: checking if '/Users/mvaltas/Projects/grind/grind.d/update' exists
debug: running /Users/mvaltas/Projects/grind/grind.d/update run
debug: requiring: core
Update run
debug: invoke _recur dir: /Users/mvaltas/Projects/grind-defs/global cmd: source
debug: _recur: /Users/mvaltas/Projects/grind-defs/global cmd: source
debug: loading: /Users/mvaltas/Projects/grind-defs/global/java
>>>global/java<<<
debug: requiring: brew
debug: requiring: appdmg
debug: brew_pkg: maven shortname: maven
debug: do_run: brew install maven
do_run: brew install maven
debug: unless: brew list --versions maven &> /dev/null
        unless: brew list --versions maven &> /dev/null
debug: __conditional_run: brew list --versions maven &> /dev/null re: ^[^0]$
debug: __iexec: brew list --versions maven &> /dev/null
debug: mark: brew list --versions maven &> /dev/null as ran
debug: call: brew list --versions maven &> /dev/null
debug: __capture_exit_code: 0
debug: __last_exit_code: 0
debug: exit didn't match ^[^0]$: SKIP
[SKIP]
```

## Show current configuration

You can inspect which configurations values `grind` will use.

`grind conf show`

```
grind configurations:
MY_GRIND_DEF_DIR=/Users/mvaltas/Projects/grind-defs
GRIND_CONF_DIR=/Users/mvaltas/Projects/grind/conf
GRIND_CONF_FILE=/Users/mvaltas/Projects/grind/conf/grind.conf
GRIND_DEF_DIR=/Users/mvaltas/Projects/grind-defs
GRIND_MACHINE_NAME=mvaltas
```
