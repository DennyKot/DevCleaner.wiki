# Installation

## Windows installer (recommended)

1. Open the repository's **Releases** page.
2. Download `DevCleaner-win-Setup.exe` and run it.
3. Start **DevCleaner** from the Start menu.

The app installs per-user to `%LocalAppData%\DevCleaner` (no admin rights needed) and bundles the .NET runtime, so nothing else is required. Uninstall via *Settings → Apps*.

> The installer is not code-signed yet, so Windows SmartScreen may show a warning. Choose *More info → Run anyway*.

### Automatic updates

On every launch DevCleaner checks GitHub Releases in the background. If a newer version exists it is downloaded (as a small delta when possible) and installed silently after you close the app; the next launch runs the new version. Failures (e.g. offline) are ignored.

Set `DEVCLEANER_NO_UPDATE=1` to disable update checks. Builds run from source and the portable zip never update.

### Upgrading from 1.0.x (MSI)

Versions up to 1.0.2 shipped as an MSI, which can't auto-update. Uninstall *DevCleaner* from *Settings → Apps* once, then install `DevCleaner-win-Setup.exe`. Settings in `%AppData%\DevCleaner` are kept.
## CLI

Download `devcleaner-cli-<version>-win-x64.zip` from the same release, extract it, and add the folder to your `PATH`:

```powershell
devcleaner scan
```

## Build from source

Requirements: [.NET 10 SDK](https://dotnet.microsoft.com/download). `git` on `PATH` is needed for Git-aware scanning.

```bash
git clone <this repo>
cd DevCleaner
dotnet run --project src/DevCleaner.Gui          # GUI
dotnet run --project src/DevCleaner.Cli -- scan  # CLI
```

Self-contained single-file executables:

```bash
dotnet publish src/DevCleaner.Gui -c Release -r win-x64 --self-contained -p:PublishSingleFile=true
dotnet publish src/DevCleaner.Cli -c Release -r win-x64 --self-contained -p:PublishSingleFile=true
```

## Data locations

| | Windows | Linux / macOS |
|---|---|---|
| Settings, stats, history | `%AppData%\DevCleaner\` | `~/.config/DevCleaner/` |
| Custom rules | `%AppData%\DevCleaner\rules\` | `~/.config/DevCleaner/rules/` |

Set the `DEVCLEANER_HOME` environment variable to use a different folder (useful for testing).
