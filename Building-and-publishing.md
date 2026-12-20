# Building and publishing

## Tests

The tests are in [Tests](https://github.com/hotdog-Studio/cliScrollMenu/tree/main/Tests) and need [Pester](https://pester.dev) 5 or newer.

```powershell
# Only the first time. Windows comes with an old Pester 3, that is what the two switches are for
Install-Module -Name Pester -Scope CurrentUser -Force -SkipPublisherCheck

Invoke-Pester -Path .\Tests
```

They do not open a menu on your screen. [How it works](How-It-Works#tests) says how the keyboard and the screen are faked.

## Releases

Jenkins builds every branch with the [Jenkinsfile](https://github.com/hotdog-Studio/cliScrollMenu/blob/main/Jenkinsfile): it runs the tests, packages the module, and a green build of `main` is released to the PowerShell Gallery.

The version comes from the git tags and the commit messages, worked out by [Scripts/ci-version.sh](https://github.com/hotdog-Studio/cliScrollMenu/blob/main/Scripts/ci-version.sh). It takes the newest `vX.Y.Z` tag and looks at the commits since:

| Commit subject | Version |
|---|---|
| `feat: ...` | minor goes up |
| a `!` before the colon (`feat!: ...`) or a `BREAKING CHANGE:` footer | major goes up |
| anything else (`fix:`, `docs:`, `chore:` ...) | patch goes up |

One release is one step, the biggest kind among its commits. Jenkins pushes the tag for it, so never tag by hand, and the `ModuleVersion` in `CliScrollMenu.psd1` stays `0.0.0`.

After the Gallery, Jenkins makes a [GitHub release](https://github.com/hotdog-Studio/cliScrollMenu/releases) of the tag. It has a link to the version on the Gallery and the package as a download.

## By hand

`build.ps1` runs the tests and copies the files that make up the module to `Release\CliScrollMenu`, and `publish.ps1` publishes that folder.

```powershell
.\build.ps1 -Version 2.0.1
$env:PSGALLERY_API_KEY = "<your key>"
.\publish.ps1
```

`.\publish.ps1 -Folder .\Release\trial` publishes to a folder and not to the Gallery, to try the publish without a key.
