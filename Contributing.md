# Contributing

Issues and PRs are welcome – new cleanup rules especially.

```powershell
dotnet build DevCleaner.slnx
dotnet test tests\DevCleaner.Tests
```

## Guidelines

- Warnings are errors. Package versions are central in `Directory.Packages.props`.
- `DevCleaner.Core` must not use OS-specific APIs; put them in a platform project.
- GUI uses compiled bindings: every template needs `x:DataType`. Keep `AutomationProperties.Name` on nav items and buttons.
- File-system tests use real temp folders (`TempTree`). Never run a real clean against your machine in tests – use `--dry-run` or temp folders, and set `DEVCLEANER_HOME` to isolate settings.
- Don't weaken the rules on the [[Safety]] page.

## License

DevCleaner is source-available under the DevCleaner Personal Use License: free for personal, non-commercial use; no commercial use, forks or redistribution without a separate license. See [LICENSE](../../LICENSE).
