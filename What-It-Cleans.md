# What It Cleans

| Category | Examples |
|---|---|
| **System & temp** | `%TEMP%`, `C:\Windows\Temp`, Windows Update download cache, thumbnail cache, DirectX shader cache |
| **Browsers** | Chrome, Edge, Brave, Opera, Firefox — cache, code cache and GPU cache only. **Never** cookies, history or passwords |
| **IDEs** | JetBrains, ReSharper, Visual Studio, VS Code (incl. Insiders, Cursor), Xcode, Android Studio, Unity caches and logs; Android SDK caches and emulator snapshots |
| **Package caches** | NuGet, npm, Yarn, pnpm, pip, Gradle, Maven, Cargo, Go, Playwright, Cypress, WinGet, Homebrew, Bun, Deno, Poetry, uv, Composer, CocoaPods, ccache, sccache, vcpkg, Hugging Face, ... |
| **Projects** | `bin`, `obj`, `TestResults`, `.vs`, `node_modules`, `.next`, `target`, `__pycache__`, `.venv`, Gradle `build`, CMake `cmake-build-*`, `Pods`, `vendor`, Unity `Library`, Unreal `Intermediate`, `.terraform`, `.dart_tool`, ... |
| **Git-ignored** | Any folder inside a Git repo that a `.gitignore` rule matches directly and that contains no tracked files |
| **Docker** | Unused images, stopped containers, unused volumes, build cache |
| **Registry** (Windows) | Recent-file lists and uninstall entries for software that is no longer installed |
| **Logs** | Crash dumps, memory/kernel dumps, Windows Error Reporting archives |

The full list lives in [builtin-rules.json](../../src/DevCleaner.Core/Rules/builtin-rules.json).

## Risk levels

| Level | Meaning | Pre-selected |
|---|---|---|
| **Safe** | Regenerated automatically, no data loss | Yes |
| **Review** | Regenerable but costly (re-download, cold boot, admin rights) | No |
| **Caution** | Could matter to you, e.g. the repo has uncommitted changes | No |

## Projects and staleness

DevCleaner looks for projects under your **project roots** (set in Settings or with `devcleaner roots add`). Each project shows its last modification date; projects untouched for 90 days (configurable) are marked **stale**. Use `--stale-only` in the CLI to clean only those.

## Running applications

Browser and IDE caches are skipped while the owning app is running (Chrome, Rider, VS Code, ...). Locked files are reported, never forced. The CLI's `--force` overrides the running-app check.
