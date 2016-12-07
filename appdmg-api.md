The `appdmg` API is a set of shortcuts for installing applications packaged in a `dmg` file.

## Usage

At your definition file start by requiring `appdmg` like so:

```bash
use "appdmg"
```

## API

### `appdmg APPNAME DMG_URI` 

```bash
use "appdmg"

appdmg "SomeApplication" "http://somehost.com/download/someApplication.dmg"
```

Where `APPNAME` is the name of the application without the `.app` extension. This is the name the API will use to write the application into `/Applications`. `DMG_URI` is the address from where the `dmg` file will be downloaded. 

#### Details

This shortcut does a lot, it uses `curl` to download the file into a temporary directory, mounts the image and scans for `.app` directories. If found, the `.app` directories are copied into `/Applications`. 

The `APPNAME` is used as a marker to run or not the installation, given an `APPNAME` an `unless_dir "/Applications/APPNAME.app"` will be called.