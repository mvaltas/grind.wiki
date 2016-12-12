
## Composing checks

Since all calls inside definitions are actually *bash* function calls it is possible to compose checks. Here's an advanced example of using [[Appdmg API|appdmg-api]] to install based not only on the presence or not of the application but also on which version is installed.

```bash
# IntelliJ installation based on version
INTELLIJ_VERSION="2016.3"

function intellij_check() {
  unless_dir "/Applications/IntelliJ IDEA.app"
  stop_on_fail

  current_version=$(xpath '/Applications/IntelliJ IDEA.app/Contents/Info.plist'  "//key[.='CFBundleShortVersionString']/following-sibling::*[1]/text()" 2> /dev/null)

  unless "[[ "${current_version}" == "${INTELLIJ_VERSION}" ]]"
}

appdmg_custom "https://download.jetbrains.com/idea/ideaIU-${INTELLIJ_VERSION}.dmg"
  unless "intellij_check"
```

Upgrading from `2016.2.5` to `2016.3` will result in:

```
do_run: _appdmg_process 'https://download.jetbrains.com/idea/ideaIU-2016.3.dmg'
	unless: intellij_check
	unless_dir: /Applications/IntelliJ IDEA.app
	unless: [[ -d "/Applications/IntelliJ IDEA.app" ]]
[SKIP]
	unless: [[ 2016.2.5 == 2016.3 ]]
[RUN]
[SKIP]
```