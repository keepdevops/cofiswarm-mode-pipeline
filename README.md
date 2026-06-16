# cofiswarm-mode-pipeline

Cofiswarm component: `mode-pipeline`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarmdev/blob/main/docs/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarmdev/blob/main/docs/MIGRATION-SPRINTS.md)

## FHS paths

| Path | Purpose |
|------|---------|
| `/etc/cofiswarm/mode-pipeline/` | config |
| `/var/lib/cofiswarm/mode-pipeline/` | state |
| `/var/log/cofiswarm/mode-pipeline/` | logs |

## Test

```bash
./test/scripts/assert-layout.sh mode-pipeline
```
