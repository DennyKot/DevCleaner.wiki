# Installation

## Windows installer (recommended)

1. Open the repository's **Releases** page.
2. Download `DevCleaner-<version>-x64.msi` and run it.
3. Start **DevCleaner** from the Start menu.

The app is installed to `C:\Program Files\DevCleaner` and bundles the .NET runtime, so nothing else is required. Installing a newer MSI upgrades the existing installation. Uninstall via *Settings → Apps*.

> The MSI is not code-signed yet, so Windows SmartScreen may show a warning. Choose *More info → Run anyway*.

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
