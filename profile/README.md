# QTA Labs

**Explore how a quantum circuit changes when it runs on a different qubit layout.** We build local tools for Qiskit developers to compare routing choices and verify that the compiled circuit preserves the input operation.

[**Open the routing explorer →**](https://qta-labs.github.io/qta-studio/) · [Run locally](https://github.com/QTA-Labs/qta-studio#local-compilation) · [Roadmap](https://github.com/QTA-Labs/.github/blob/main/ROADMAP.md) · [Ask a question](https://github.com/QTA-Labs/qta-studio/discussions)

## Try a 30-second experiment

Open **Interleave** on a **Ring**. Compare seeds 0 and 2. Both use 14 CX gates, but the depth drops from 10 to 9. Select a physical link to see which gates use it. Switch to **Line** and see what changes.

[![QTA Studio showing the four recorded routing trials for Interleave on a six-qubit ring](https://raw.githubusercontent.com/QTA-Labs/qta-studio/main/preview.png)](https://qta-labs.github.io/qta-studio/)

The browser demo uses recorded examples. You can try it without an account or a hardware connection. For your own OpenQASM, run Studio locally.

## Build and reproduce

| Project | Start here |
| --- | --- |
| [Studio](https://github.com/QTA-Labs/qta-studio) | Inspect circuit layouts, highlight CX gates and export a trial as JSON. |
| [Python SDK](https://github.com/QTA-Labs/qta-sdk) | Compare Qiskit candidates by CX count, depth and seed. |
| [Benchmarks](https://github.com/QTA-Labs/qta-benchmarks) | Reproduce the baseline on synthetic circuits and check equivalence with the final layout. |

## Work with us

Interested in evaluating routing on your workload? [Start a discussion](https://github.com/QTA-Labs/qta-studio/discussions) with the circuit family, approximate width, topology and metric you care about. Keep proprietary circuits, credentials and customer data out of public posts.
