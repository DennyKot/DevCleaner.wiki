# Releasing

Releases are built by [.github/workflows/release.yml](../../.github/workflows/release.yml) when a version tag is pushed.

```powershell
git tag v1.2.0
git push origin v1.2.0
```

The workflow runs on `windows-latest` and:

1. Runs the tests.
2. Publishes the GUI and CLI self-contained for `win-x64`, stamped with the tag version.
3. Builds `DevCleaner-<version>-x64.msi` with WiX v5 from [installer/DevCleaner.wxs](../../installer/DevCleaner.wxs).
4. Zips the CLI as `devcleaner-cli-<version>-win-x64.zip`.
5. Creates a GitHub Release with generated notes and both assets.

Tags must be `v` + `major.minor.patch` – MSI versions can't contain pre-release suffixes like `-beta`.

## Building the MSI locally

```powershell
dotnet tool install --global wix --version 5.*
dotnet publish src\DevCleaner.Gui -c Release -r win-x64 --self-contained -o out\gui
wix build installer\DevCleaner.wxs -arch x64 -d Version=0.1.0 -d PublishDir=$PWD\out\gui -o out\DevCleaner.msi
```

## Notes

- Never change the `UpgradeCode` in `DevCleaner.wxs`; it links versions so new MSIs upgrade old ones.
- The CLI isn't in the MSI because `devcleaner.exe` and `DevCleaner.exe` collide on case-insensitive file systems.
- The MSI is unsigned. Add a signing step (e.g. Azure Trusted Signing) to avoid SmartScreen warnings.
