# cofiswarm-mode-pipeline

Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).

Go HTTP mode plugin that runs the **pipeline** orchestration mode for
`cofiswarm-dispatch`: agents execute in sequence, and each stage receives the
previous agent's output.

Owner: Bret Kuhne, Coficube LLC. Licensed under Apache-2.0 (see `LICENSE`).

## What it does

This binary is a thin process wrapper around
[`cofiswarm-mode-sdk`](https://github.com/keepdevops/cofiswarm-mode-sdk)
(`mode.NewServer("mode-pipeline", …)`). Almost all request handling and
pipeline logic live in the SDK; this repo wires config, listen address,
optional observer-bus presence, and graceful shutdown.

**Pipeline behavior** (SDK `runPipeline` / `StreamPipeline`):

1. Load the agent roster from `swarm_config_path` /
   `COFISWARM_SWARM_CONFIG` / `$XDG_CONFIG_HOME/cofiswarm/config/swarm-config.json`.
2. Choose order from `mode_config.agents` when present; otherwise use every
   roster agent except one named `synthesis`.
3. Call each supported engine (`llama`, `mlx`, `vllm`) in order. Stage 1 gets
   the user prompt; later stages get a staged prompt that includes the
   original task plus the previous agent's output.
4. Optional RAG: if `mode_config.rag` carries a `block` and `agents` list
   (forwarded by dispatch), the block is prepended for matching agents.
5. Return a JSON envelope (`mode`, `agents`, `final`, `meta`). `final` is the
   last successful stage output. Without a reachable roster/agents, execute
   returns a stub envelope (`meta.stub: true`).

Legacy C++ under `legacy/cpp/` is a reference from the coordinator monolith
(sequential stages, synthesizer, stage compaction, presets). It is **not**
built by this Makefile; the running service is the Go binary.

## How it fits in Cofiswarm

Cofiswarm Go repos are self-supporting modules of a larger Go application.
Dispatch resolves mode `pipeline` and calls this service's `/v1/execute` or
`/v1/execute/stream`. Typical sibling URLs in the example config:

| Service | Example URL |
|---------|-------------|
| dispatch | `http://127.0.0.1:8010` |
| agent-registry | `http://127.0.0.1:8012` |
| slot-manager | `http://127.0.0.1:8013` |
| kvpool | `http://127.0.0.1:8014` |
| **mode-pipeline (this)** | `http://127.0.0.1:8022` |

Shared contract: [`cofiswarm-mode-sdk`](https://github.com/keepdevops/cofiswarm-mode-sdk).
Observer presence (optional): [`cofiswarm-observer-sdk`](https://github.com/keepdevops/cofiswarm-observer-sdk).

## Requirements

- Go **1.25** (see `go.mod`)
- Network access to fetch module deps on first build
- A YAML config with `dispatch_url` and `slot_manager_url` (validated at startup)
- For real inference (not stubs): a swarm roster JSON and healthy agent backends
  on their ports

## Install / build

```bash
make build
# → bin/cofiswarm-mode-pipeline
```

Equivalent:

```bash
go build -o bin/cofiswarm-mode-pipeline ./cmd/cofiswarm-mode-pipeline
```

Tests (layout + config gate + Go unit tests for bus routes):

```bash
make test
go test ./...
```

Docker: multi-stage `Dockerfile` (`EXPOSE 8022`). The image entrypoint is the
binary alone; supply config via `COFISWARM_MODE_CONFIG` or mount the default
XDG path. Docker build was not run in the environment used to write this README.

## Usage

```bash
make build
./bin/cofiswarm-mode-pipeline \
  -config test/standalone/config/cofiswarm/mode-pipeline/mode-pipeline.yaml
```

Default listen from that config: `:8022`. Override with `-listen`.

```bash
# liveness
curl -sS http://127.0.0.1:8022/healthz
# → ok

# mode + neighbour URLs from config
curl -sS http://127.0.0.1:8022/v1/info
# → {"mode":"mode-pipeline","dispatch_url":"…","slot_manager_url":"…"}

# non-streaming execute (POST, JSON body with non-empty "prompt")
curl -sS -X POST http://127.0.0.1:8022/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"say hello in one word","mode_config":{"agents":["architect","coder"]}}'

# SSE streaming execute
curl -sS -N -X POST http://127.0.0.1:8022/v1/execute/stream \
  -H 'Content-Type: application/json' \
  -H 'X-Session-Id: sess-demo' \
  -d '{"prompt":"say hello","mode_config":{"agents":["architect","coder"]}}'
```

Flags:

| Flag | Meaning |
|------|---------|
| `-config` | Mode YAML path (else `COFISWARM_MODE_CONFIG`, else XDG default below) |
| `-listen` | Listen address override (else YAML `listen`, else SDK default `:8020`) |

### HTTP API

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/healthz` | Liveness (`ok`) |
| GET | `/v1/info` | `mode`, `dispatch_url`, `slot_manager_url` |
| POST | `/v1/execute` | Run pipeline; JSON envelope. Empty prompt → HTTP 400 |
| POST | `/v1/execute/stream` | Same run as SSE (`session`, `stage`, `token`, `agent_done`, `metrics`, `done` / `error`) |

### Optional observer presence

Default-off. When set:

| Env | Effect |
|-----|--------|
| `COFISWARM_NATS_URL` | Connect as NATS service component; serve `swarm.observer.mode.pipeline.info` and `.health` |
| `COFISWARM_BRIDGE_URL` | Announce online/offline via zmq-bridge HTTP presence |
| `COFISWARM_ZMQ_PUBLISH_ADDR` | Direct ZMQ publish path inside observer-sdk `StartPresence` (takes precedence over bridge URL when set) |

SIGINT/SIGTERM: goodbye on the bus (if enabled), then HTTP shutdown (5s timeout).

## Configuration

Example: `configs/mode-pipeline.yaml.example` and
`test/standalone/config/cofiswarm/mode-pipeline/mode-pipeline.yaml`.

| Field | Required | Notes |
|-------|----------|-------|
| `mode` | no | Defaults to `mode-pipeline` from the binary |
| `listen` | no | e.g. `:8022` |
| `dispatch_url` | **yes** | Startup fails if missing |
| `slot_manager_url` | **yes** | Startup fails if missing; `/v1/execute` probes `{url}/healthz` but does not fail the request if unreachable |
| `kvpool_url` | no | Recorded in config; not used by this binary itself |
| `agent_registry_url` | no | Same |
| `swarm_config_path` | no | Roster JSON; else env / XDG default |
| `infer_host` | no | Inference host (default `127.0.0.1`) |
| `default_max_tokens` | no | Default 256 when unset / non-positive |

Env overrides (SDK; logged when applied):

| Env | Overrides |
|-----|-----------|
| `COFISWARM_MODE_CONFIG` | Default config path when `-config` is omitted |
| `COFISWARM_DISPATCH_URL` | `dispatch_url` |
| `COFISWARM_SLOT_MANAGER_URL` | `slot_manager_url` |
| `COFISWARM_KVPOOL_URL` | `kvpool_url` |
| `COFISWARM_AGENT_REGISTRY_URL` | `agent_registry_url` |
| `COFISWARM_SWARM_CONFIG` | `swarm_config_path` |
| `COFISWARM_AGENT_HOST` | `infer_host` |

Default config file when neither `-config` nor `COFISWARM_MODE_CONFIG` is set:

`$XDG_CONFIG_HOME/cofiswarm/mode-pipeline/mode-pipeline.yaml`
(else `~/.config/cofiswarm/mode-pipeline/mode-pipeline.yaml`).

Standalone test layout lives under `test/standalone/` (XDG-shaped). Source
`test/scripts/env.sh` to point XDG roots at that tree.

## Status / limitations

- **Verified**: `make build`, `make test`, `go test ./...`, process start on
  `:8022`, `/healthz`, `/v1/info`, `/v1/execute` (stub without roster), empty
  prompt → 400, `/v1/execute/stream` error when swarm config is missing.
- **Stub path**: Without a readable swarm roster, execute returns
  `meta.stub: true` and echoes the prompt; it does not call models.
- **Go vs legacy C++**: The Go/SDK pipeline is simpler than `legacy/cpp/` (no
  synthesizer pass, stage compaction, quality-pass skip, or preset stage
  prompts in the Go path).
- **Legacy C++** is reference-only here; not compiled by `make`.
- **Docker** image exists; build/run not verified while writing this README.
- **Presence** paths were not exercised against a live NATS or bridge in this
  verification pass (code-reviewed only).
- Repo tests are thin: directory layout + YAML field gate + bus reply unit
  tests — no end-to-end inference fixture.

## License

Apache License 2.0. Copyright 2026 Bret Kuhne, Coficube LLC. See `LICENSE`.
