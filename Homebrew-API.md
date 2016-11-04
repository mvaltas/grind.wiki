# Homebrew API

The `brew` API is a set of shortcuts for interacting with `homebrew`

## Usage

At your definition file start by requiring `brew` like so:

```bash
use "brew"
```

## API

### `brew_pkg`
Installs a homebrew package if is not already installed.

```bash
use "brew"
brew_pkg "vim"
```

This is equivalent of writing:

```bash
do_run "brew install vim"
  unless "brew list --versions vim &> /dev/null"
```

### `brew_cask`
Install a homebrew cask if it is not already installed.

```bash
use "brew"
brew_cask "hipchat"
```

This is equivalent of writing:

```bash
do_run "brew cask install hipchat"
  unless "brew cask list --versions hipchat &> /dev/null"
```