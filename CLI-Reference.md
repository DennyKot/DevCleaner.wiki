# CLI Reference

Run `devcleaner <command> --help` for all options.

## Scan and clean

```bash
devcleaner scan                                   # everything, grouped by category
devcleaner scan -c DotNetProjects NodeProjects --json
devcleaner scan --export report.html              # HTML / CSV / JSON by extension

devcleaner clean --dry-run                        # preview, deletes nothing
devcleaner clean --max-risk Review --stale-only   # include Review items, stale projects only
devcleaner clean -c Browsers --force --yes        # ignore running browser, no prompt
devcleaner clean --dry-run -o preview.csv         # --format overrides the extension
```

## Tools

```bash
devcleaner search C:\work --temp-files --older-than-days 30
devcleaner search D:\ --min-size 1GB --ext .iso .zip
devcleaner dupes ~/Downloads ~/Documents --min-size 10MB
devcleaner usage C:\Users\me --depth 2
```

## Configuration

```bash
devcleaner roots add C:\work                      # where to look for projects
devcleaner roots stale-days 60
devcleaner exclude add C:\work\legacy-app --reason "keep build output"
devcleaner rules list
devcleaner rules validate my-rules.json
```

## History

```bash
devcleaner stats                                  # lifetime freed space by category
devcleaner history --details
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Partial – some items skipped or failed |
| `2` | Error |
