# cofiswarm-mode-pipeline

Mode plugin service (pipeline) — HTTP execute endpoint for `cofiswarm-dispatch`.

- SDK: [cofiswarm-mode-sdk](../cofiswarm-mode-sdk)
- Legacy C++: `legacy/cpp/`
- Config gate: `dispatch_url` + `slot_manager_url` in `test/standalone/config/cofiswarm/mode-pipeline/mode-pipeline.yaml`

## Run

```bash
make build
./bin/cofiswarm-mode-pipeline -config test/standalone/config/cofiswarm/mode-pipeline/mode-pipeline.yaml
```

Default listen: `:8022`
