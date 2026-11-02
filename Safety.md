# Safety

DevCleaner deletes files, so safety is built into the engine rather than the UI:

- **Permanent delete is a visible choice.** The GUI deletes permanently by default; uncheck **Delete permanently** to use the Recycle Bin. The CLI uses the Recycle Bin unless `--permanent` is passed.
- **Dry run** shows exactly what would be removed without touching anything.
- **Hard-coded guard** never deletes a drive root, your user profile, `Windows`, `Program Files`, AppData roots, `.ssh`, or any parent of them.
- **No symlink or junction following.**
- **Rule targets** can't contain `..` or path separators.
- **Exclusions** – right-click any project or folder (or use `devcleaner exclude add`) and it will never be scanned or cleaned again.
- **Running apps** – caches of running browsers and IDEs are skipped; locked files are reported, not forced.
- **Git awareness** – Git-ignored folders are offered only when the folder itself matches an ignore rule and holds no tracked files. IDE settings, `.env*` and `secrets/` are never offered. Repos with uncommitted changes are raised to *Caution*.
- **Registry** – only two well-defined key families are touched, and a `.reg` backup is written before every change.
- **Browsers** – only cache folders; never cookies, history or passwords.
