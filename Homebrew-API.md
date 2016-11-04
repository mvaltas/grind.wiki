# Homebrew API

The `brew` API is a set of shortcuts for interacting with `homebrew`

## Usage

At your definition file start by requiring `brew` like so:

     use "brew"

## API

### `brew`
Installs a homebrew package if is not already installed.

    use "brew"
    brew "vim"

This is equivalent of writing:

    do_run "brew install vim"
      unless "brew list --versions vim &> /dev/null"
