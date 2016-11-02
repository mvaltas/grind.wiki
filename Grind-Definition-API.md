# Core

## Lazy run

### `do_run` - Bash line that will be called depending on `lazy run checks`.

    do_run "brew install httpie"
     unless_on_path "http"

## Eager run
* `run` - Bash line that will be called immediately.

## Lazy run checks
`unless`
`unless_file`
`unless_dir`
`unless_on_path`
`if_`

## Control
`stop_on_fail`