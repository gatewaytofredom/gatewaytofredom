# gateway

*Wandering interests, typically looking for ways to speed things up.*

---

## The `p*` Performance Suite

**`p`** stands for **performance**: a family of **zero-external-dependency**, runtime-dispatched **SIMD** (`AVX2` / `SSE2` / `ARM64 NEON` + scalar fallback) drop-in replacements for widely used pure-Python and Go hot paths.

Every release is verified across a **3-tier physical hardware matrix** — Intel Core i5-12400 (`AVX2`), Apple M4 (`ARM64 NEON`), and an Intel Atom x5-Z8350 (`SSE2` non-AVX `SIGILL` gate) — and shadow-tested locally against full upstream test suites.

### Python (`cp39-abi3`, `gil_used = false`, PEP 561 typed)

| Package | Drop-In For | Headline Speedup | Shadow-Tested Against |
|---|---|---:|---|
| **[`pidna`](https://github.com/gatewaytofredom/pidna)** | `idna` | **68×–418×** | `urllib3`, `requests`, `email-validator` |
| **[`pdateutil`](https://github.com/gatewaytofredom/pdateutil)** | `python-dateutil` | **5.3×–19.3×** | `dateutil`, `botocore`, `celery` |
| **[`ph11`](https://github.com/gatewaytofredom/ph11)** | `h11` | **13.7×** | `httpcore`, `httpx`, `uvicorn` |
| **[`ppathspec`](https://github.com/gatewaytofredom/ppathspec)** | `pathspec` | **7.8×–11.8×** | `yamllint`, `hatchling`, `black` |
| **[`pjmespath`](https://github.com/gatewaytofredom/pjmespath)** | `jmespath` | **8.0×–10.3×** | `jmespath.py`, `botocore`, `aws-cli` |
| **[`pmultipart`](https://github.com/gatewaytofredom/pmultipart)** | `python-multipart` | **1.9×–12.8×** | `python-multipart`, `starlette`, `fastapi`, `gradio` |
| **[`phpack`](https://github.com/gatewaytofredom/phpack)** | `hpack` | **6.5×–7.4×** | `h2`, `httpx`, `hypercorn` |
| **[`psqlparse`](https://github.com/gatewaytofredom/psqlparse)** | `sqlparse` | **2.0×–97.1×** | `django-debug-toolbar`, `pgcli`, `mycli` |
| **[`pjson-rs`](https://github.com/gatewaytofredom/pjson-rs)** | `partial-json-parser` | **14×–341×** | Streaming LLM JSON tool calls |

### Go & Low-Level Systems

| Project | Description |
|---|---|
| **[`pjson`](https://github.com/gatewaytofredom/pjson)** | Zero-dep streaming partial JSON parser in Go (`1.33 GB/s` AVX2, `1.62 GB/s` Apple M4 NEON, `-tags purego` fallback) |
| **[`per-cpu-optimized-ggml-kernels`](https://github.com/gatewaytofredom/per-cpu-optimized-ggml-kernels)** | Hand-tuned per-microarchitecture assembly kernels for `ggml` |

---

### Design Principles
- **Zero transitive runtime dependencies** — stdlib only in Go; `pyo3` only in Python wheels.
- **No `SIGILL` surprises** — runtime feature detection (`AVX2` → `SSE2` → scalar; `NEON` on ARM64), verified on real non-AVX hardware.
- **Drop-in contracts** — differential fuzzing (`Hypothesis` / `testing.F`), adversarial/DoS tests, multi-threaded concurrency, and leak checks.
- **Verifiable releases** — SSH-signed commits/tags, PyPI Trusted Publishing (OIDC), and SLSA build provenance attestations.
