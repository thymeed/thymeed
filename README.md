# Thymeed
[ORCID](https://orcid.org/0009-0007-2351-2374)

Systems engineer and independent researcher working on agent infrastructure, formal verification, and deterministic tooling in TypeScript, Python, Rust, and Lean 4.

## Verification & Research

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24674738.svg)](https://doi.org/10.5281/zenodo.24674738) **Three-colour Rado numbers for `ax + by = (a - b)z`** (2026): 31 exact values of `R_3` (26 with no earlier source found); each certified by a checked colouring and an LRAT proof accepted by `cake_lpr`, and cross-checked with a second SAT encoder. A constructive lower bound for odd `a` is proved in core Lean 4 (no Mathlib).
- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24189909.svg)](https://doi.org/10.5281/zenodo.24189909) **Three-colour Rado numbers for `ax + by = cz` with three distinct coefficients** (2026): exact values for 73 equations, each with a checked colouring and unsatisfiability proofs from two independent SAT encodings, all accepted by `cake_lpr`. Separately certifies `R_3(11x + 7y = 8z) = 464` with one encoder via a 243-cube decomposition (198.5 GiB of proofs not deposited, hashes only).
- **[ssm-state-quantization](https://github.com/thymeed/ssm-state-quantization)** · Python, PyTorch, Mamba-2: post-training quantization of Mamba-2's recurrent state, using a custom sequential scan (max logit delta 1.1 × 10⁻³) and paired bootstrap confidence intervals across decay bands.
- **[replication-criterion](https://github.com/thymeed/replication-criterion)** · Python: pre-registered criterion that a machine is self-replicating only if it can produce every subsystem whose failure would stop replication, starting from a stated bootstrap kit and using only its environment; applied across control, power, and gain; every leg ends at an unmeasured quantity, not a demonstrated impossibility.

## Merged open-source work

- **[goose #12993](https://github.com/aaif-goose/goose/pull/12993), [#13487](https://github.com/aaif-goose/goose/pull/13487)** (Rust): preserved image support for renamed custom providers by sharing catalog-aware vision lookup between the SDK and the provider registry.
- **[goose #14200](https://github.com/aaif-goose/goose/pull/14200)** (Rust): started a fresh OpenTelemetry trace for each ACP prompt that arrives without a `traceparent`, so turns no longer nest under one long trace; added a regression test that checks each turn starts a root trace.
- **[repowise #4729](https://github.com/repowise-dev/repowise/pull/4729), [#4806](https://github.com/repowise-dev/repowise/pull/4806), [#4350](https://github.com/repowise-dev/repowise/pull/4350)** (Python): added Dapr pub/sub topic extraction across .NET, Java, JavaScript, Python, and Go, and fixed a flaky repo-timeout test on slow runners.
- **[octofs #16](https://github.com/Muvon/octofs/pull/16)** (Rust): added the initial unit tests for `request_ctx` (hint dedupe, scoping, and view-cache access).
- **[cubrid-mcp-server #369](https://github.com/cubrid-lab/cubrid-mcp-server/pull/369), [#374](https://github.com/cubrid-lab/cubrid-mcp-server/pull/374)** (Python): added configuration tests for boolean aliases and for named connections not inheriting bare settings.
- **[PolyStrata #716](https://github.com/simplexai-labs/PolyStrata/pull/716)** (benchmark data): contributed RTX 3070 results from the project's benchmark protocol, shipped in release v0.2.20-poly.15.

## Systems & Agent Infrastructure

- **[agent-workshop](https://github.com/thymeed/agent-workshop)** · Node.js, Electron, SSE: in-process live telemetry bridge and session replay for Cursor Agents and Claude Code, with a secret-redacting JSONL event log, loopback Host/Origin checks, and Playwright CI. [Download](https://github.com/thymeed/agent-workshop/releases/latest)
- **[agent-loop](https://github.com/thymeed/agent-loop)** · Python, LangGraph, Docker: lead–worker–reviewer loop in which a locked-down container sandbox and deterministic checks, not the models, decide what passes.
- **[Squirrow](https://github.com/thymeed/Squirrow)** · TypeScript, React, Vite: local-first, offline memory manager with a React-free `src/core`, storage behind a `Repository` interface, single-boundary parsing (`parseSnapshot`), and o200k token-budget packing (Auto-pick with the real tokenizer takes 1.9 s at 50,000 entries in the Node benchmark). [Live app](https://squirrow.thymeed.workers.dev)
- **[autolab](https://github.com/thymeed/autolab)** · Python, PyTorch: pre-registered ML experiment harness: the question and the effect-size rule for a finding are fixed before any run.

TypeScript · Python · Rust · Lean 4 · JavaScript · Electron · React · LangGraph · PyTorch · Docker · SAT/LRAT
