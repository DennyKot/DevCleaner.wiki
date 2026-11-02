# Custom Rules

Add cleanup targets without recompiling: drop a `.json` file into `%AppData%\DevCleaner\rules\` (`~/.config/DevCleaner/rules/` on Linux/macOS). Comments are allowed.

## Project rules (`markers` + `targets`)

Matches folders next to a marker file, anywhere under your project roots.

```jsonc
{ "id": "unity-library", "name": "Unity Library", "category": "OtherProjects", "risk": "Safe",
  "markers": [ "ProjectVersion.txt" ], "targets": [ "Library", "Temp", "obj" ] }
```

Targets must be plain folder names – no `..` and no path separators.

## Path rules (`paths`)

Matches fixed locations.

```jsonc
{ "id": "android-avd-cache", "name": "Android emulator cache", "category": "Custom", "risk": "Review",
  "paths": [ "{home}/.android/avd/*.avd/cache" ], "contentsOnly": true, "processes": [ "qemu-system-x86_64" ] }
```

Supported placeholders: `{home}` / `~`, `{temp}`, `{appdata}`, `{localappdata}`, `{nugetpackages}`, `%ENV%` variables and `*` wildcards.

## Fields

| Field | Description |
|---|---|
| `id` | Unique identifier |
| `name` | Display name |
| `category` | e.g. `SystemTemp`, `Browsers`, `Ide`, `PackageCaches`, `Logs`, `OtherProjects`, `Custom` |
| `risk` | `Safe`, `Review` or `Caution` |
| `markers` / `targets` | Project rule: marker files and folder names to clean |
| `paths` | Path rule: locations to clean |
| `contentsOnly` | Empty the folder but keep the folder itself |
| `processes` | Skip while any of these processes is running |
| `os` | Limit to `Windows`, `Linux`, `MacOS` |
| `note` | Extra info shown to the user |

Validate a file with `devcleaner rules validate my-rules.json`. The built-in rules in [builtin-rules.json](../../src/DevCleaner.Core/Rules/builtin-rules.json) use the same format.
