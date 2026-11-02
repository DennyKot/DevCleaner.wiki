# Architecture

```
src/
  DevCleaner.Core               scan & clean engines, rules, providers, search, duplicates, disk usage (no OS APIs)
  DevCleaner.Platform.Windows   Recycle Bin, Restart Manager lock detection, registry provider
  DevCleaner.Platform.Unix      Linux/macOS placeholder
  DevCleaner.Infrastructure     JSON settings/exclusions/stats/history + composition root (AppHost)
  DevCleaner.Gui                Avalonia desktop app (MVVM, CommunityToolkit.Mvvm)
  DevCleaner.Cli                System.CommandLine + Spectre.Console
tests/
  DevCleaner.Tests              xUnit, real temp folders
installer/
  DevCleaner.wxs                WiX MSI definition
```

## Key abstractions

| Type | Role |
|---|---|
| `IPlatformServices` | Everything OS-specific: trash, lock detection, process checks |
| `ICleanupProvider` | A source of findings (rules, Docker, Git-ignored, registry) |
| `ICustomCleaner` | Cleans non-file items (Docker prune, registry keys) |
| `ScanEngine` | Runs providers, annotates project findings with Git dirty state |
| `CleanEngine` | The only path to deletion; enforces `SafetyGuard` and exclusions |
| `GitInspector` | Shells out to `git`, cached per repo |
| `DataStore` | JSON persistence for settings, stats and history |

## Extending

- **New cleanup target** – add an entry to `builtin-rules.json` (data, not code). See [[Custom Rules]].
- **New cleanup source** – implement `ICleanupProvider` (plus `ICustomCleaner` for non-file items) and register it in `AppHost.Create`.
- **New platform** – implement `IPlatformServices` in a platform project; engines, rules, GUI and CLI stay unchanged.

## Duplicate finder

Three-stage comparison: file size → 4 KB prefix hash → full xxHash64. The oldest copy is kept.
