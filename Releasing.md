# Releasing

Releases are built by [.github/workflows/release.yml](../../.github/workflows/release.yml) when a version tag is pushed.

```powershell
git tag v1.2.0
git push origin v1.2.0
```

The workflow runs on `windows-latest` and:

1. Runs the tests.
2. Publishes the GUI and CLI self-contained for `win-x64`, stamped with the tag version.
3. Downloads the previous release with `vpk download github` and packs the GUI with [Velopack](https://velopack.io) (`vpk pack`), producing `DevCleaner-win-Setup.exe`, a portable zip, full and delta `.nupkg` packages and the `releases.win.json` / `RELEASES` feed.
4. Zips the CLI as `devcleaner-cli-<version>-win-x64.zip`.
5. Creates a GitHub Release with generated notes and all assets.

Installed apps read the update feed from the **latest** GitHub Release, so every Velopack asset must be attached to it. Tags must be `v` + semver (`major.minor.patch`).

## Packing locally

```powershell
dotnet tool install --global vpk --version 1.2.161
dotnet publish src\DevCleaner.Gui -c Release -r win-x64 --self-contained -p:Version=0.1.0 -o out\gui
vpk pack --packId DevCleaner --packVersion 0.1.0 --packDir out\gui --mainExe DevCleaner.exe -o out\releases
```

## Testing updates locally

`DEVCLEANER_UPDATE_URL` replaces the GitHub feed with a local folder (or URL). Use it to test a full update cycle without publishing:

```powershell
$r = "$env:TEMP\dc-releases"
function Pack($v) {
  dotnet publish src\DevCleaner.Gui -c Release -r win-x64 --self-contained -p:Version=$v -o "$env:TEMP\dc-gui-$v"
  vpk pack --packId DevCleaner --packVersion $v --packDir "$env:TEMP\dc-gui-$v" --mainExe DevCleaner.exe -o $r
}

Pack 0.0.1
& "$r\DevCleaner-win-Setup.exe"          # installs 0.0.1 to %LocalAppData%\DevCleaner and launches it; close it

Pack 0.0.2                                # adds full + delta packages to the same feed

$env:DEVCLEANER_UPDATE_URL = $r
& "$env:LocalAppData\DevCleaner\DevCleaner.exe"   # downloads 0.0.2 in the background; close the app after a few seconds
& "$env:LocalAppData\DevCleaner\DevCleaner.exe"   # now runs 0.0.2
```

Check the version with `(Get-Item "$env:LocalAppData\DevCleaner\current\DevCleaner.exe").VersionInfo.ProductVersion`. Logs are in `%LocalAppData%\DevCleaner\velopack.log`. Uninstall afterwards via *Settings → Apps*, and remove `$r` and the `dc-gui-*` folders.
## Notes

- Never change `--packId DevCleaner`; installed apps use it to find their updates.
- Keep the `vpk` tool version in `release.yml` in sync with the `Velopack` package in `Directory.Packages.props`.
- The update check is in `src/DevCleaner.Gui/AutoUpdater.cs`; `VelopackApp.Build().Run()` must stay first in `Program.Main`.
- The CLI isn't packaged with the GUI because `devcleaner.exe` and `DevCleaner.exe` collide on case-insensitive file systems.
- Packages are unsigned. Add a signing step (e.g. Azure Trusted Signing, `vpk pack --azureTrustedSignFile`) to avoid SmartScreen warnings.