hi,

im gateway

sometimes i make things, sometimes things make things for me

these are some of those things;

## `p*`erformance

A family of **zero-external-dependency**, runtime dispatched **SIMD** drop-in replacements for widely used pure-Python and Go hot paths. (`AVX2` / `SSE2` / `ARM64 NEON` + scalar fallback)

Every release is verified using 3 different  systems Intel Core i5-12400 (`AVX2`), Apple M4 (`ARM64 NEON`), and an Intel Atom x5-Z8350 (`SSE2` non-AVX `SIGILL` gate)

### Python (`cp39-abi3`, `gil_used = false`, PEP 561 typed)

| Package | Drop-In For | Speedup | Tested Against |
|---|---|---:|---|
| **[`ppackaging`](https://github.com/gatewaytofredom/ppackaging)** | `packaging` | **1.6×–18.5×** | `pip-audit`, `pip-tools`, `pdm` |
| **[`pidna`](https://github.com/gatewaytofredom/pidna)** | `idna` | **68×–418×** | `urllib3`, `requests`, `email-validator` |
| **[`pdateutil`](https://github.com/gatewaytofredom/pdateutil)** | `python-dateutil` | **5.3×–19.3×** | `dateutil`, `botocore`, `celery` |
| **[`ph11-rs`](https://github.com/gatewaytofredom/ph11-rs)** | `h11` | **13.7×** | `httpcore`, `httpx`, `uvicorn` |
| **[`ppathspec`](https://github.com/gatewaytofredom/ppathspec)** | `pathspec` | **7.8×–11.8×** | `yamllint`, `hatchling`, `black` |
| **[`pjmespath`](https://github.com/gatewaytofredom/pjmespath)** | `jmespath` | **8.0×–10.3×** | `jmespath.py`, `botocore`, `aws-cli` |
| **[`pmultipart`](https://github.com/gatewaytofredom/pmultipart)** | `python-multipart` | **1.9×–12.8×** | `python-multipart`, `starlette`, `fastapi`, `gradio` |
| **[`phpack`](https://github.com/gatewaytofredom/phpack)** | `hpack` | **6.5×–7.4×** | `h2`, `httpx`, `hypercorn` |
| **[`pisodate`](https://github.com/gatewaytofredom/pisodate)** | `isodate` | **4.0×–12.2×** | `streamlink`, `python-zeep`, `openapi-core` |
| **[`psqlparse-rs`](https://github.com/gatewaytofredom/psqlparse-rs)** | `sqlparse` | **2.0×–97.1×** | `django-debug-toolbar`, `pgcli`, `mycli` |
| **[`pcroniter`](https://github.com/gatewaytofredom/pcroniter)** | `croniter` | **20.9×–87.2×** | `apache/airflow`, `sqlmesh`, `flytekit` |
| **[`pjson-rs`](https://github.com/gatewaytofredom/pjson-rs)** | `partial-json-parser` | **14×–341×** | Streaming LLM JSON tool calls |

### Go & Low-Level Systems

| Project | Description |
|---|---|
| **[`pjson`](https://github.com/gatewaytofredom/pjson)** | Zero-dep streaming partial JSON parser in Go (`1.33 GB/s` AVX2, `1.62 GB/s` Apple M4 NEON, `-tags purego` fallback) |
| **[`per-cpu-optimized-ggml-kernels`](https://github.com/gatewaytofredom/per-cpu-optimized-ggml-kernels)** | Hand-tuned per-microarchitecture assembly kernels for `ggml` |

