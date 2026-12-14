# UDYAT Scoop bucket

Install [Tonka](https://github.com/nilparra-dev/tonka) on Windows x64 or ARM64
with [Scoop](https://scoop.sh/). Run these commands in PowerShell:

```powershell
scoop bucket add udyat https://github.com/nilparra-dev/scoop-bucket
scoop install udyat/tonka
tonka --version
```

Follow the [quickstart](https://tonka.udyat.dev/docs/) to try Tonka in a Git repository.
The optional agent skill is at `$(scoop prefix tonka)\skills\tonka\SKILL.md`.

Use `scoop update tonka` to upgrade or `scoop uninstall tonka` to remove it.

## Updating the manifest

Run `& "$(scoop prefix scoop)\bin\checkver.ps1" tonka -Dir .\bucket -Update`
from this checkout. Review the release version and both ZIP checksums before
opening a pull request. CI tests the manifest on Windows x64 and ARM64.
