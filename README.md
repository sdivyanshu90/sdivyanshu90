<picture>
  <source media="(max-width: 600px)" srcset="./assets/systems-cover-mobile.svg">
  <img src="./assets/systems-cover.svg" width="100%" alt="Divanshu Sharma · Applied AI and ML systems · Agent runtimes, observability, and model evaluation.">
</picture>

I build and debug systems around language models. Three questions run through my work: who pays for the next copy of an event, what happens when an agent’s history grows, and can I trust the score at the end of a run?

[Portfolio](https://div90.vercel.app/) &nbsp; / &nbsp; [Résumé](./Divanshu_Resume.pdf) &nbsp; / &nbsp; [Merged work on GitHub](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Asdivyanshu90)

## Inside two merged patches

[![Laminar benchmark: median dispatch and encode time, 667 ms to 19 ms. Peak resident memory, 66.7 MiB to 4.3 MiB.](./assets/laminar-fanout.svg)](https://github.com/lmnr-ai/lmnr/pull/2838)

**One event, 64 viewers.** Everyone watching the same trace needs identical bytes. I changed Laminar’s Rust backend to encode each broadcast once and share the frame across local connections. Median dispatch and encode time fell from **667 ms to 19 ms**, and peak RSS from **66.7 MiB to 4.3 MiB**, across three local runs with 64 receivers and 25 broadcasts of a 256 KiB payload. [Read the merged patch ↗](https://github.com/lmnr-ai/lmnr/pull/2838)

[![Rowboat benchmark: median sweep time, 602.32 ms to 29.34 ms for 100,000 references. An index advances along a stationary queue.](./assets/rowboat-queue.svg)](https://github.com/rowboatlabs/rowboat/pull/1483)

**Move the cursor. Leave the queue in place.** Rowboat’s retention sweep shifted an array every time it visited an ID. I changed it to walk the array by index, including child references appended along the way. The median fell from **602.32 ms to 29.34 ms** in 11 isolated Node.js runs with 100,000 references, a stub session repository, and an empty turn-file tree. [Read the merged patch ↗](https://github.com/rowboatlabs/rowboat/pull/1483)

## Try the gateway

**One request. Two healthy routes. Then the first provider disconnects.** Choose when to cut the connection and see what my router can still deliver.

[Disconnect before the first chunk →](./early.md) &nbsp; / &nbsp; [Disconnect after the first chunk →](./late.md)

## Beyond the benchmarks

**Mastra.** My merged contributions include fixing shutdown to drain buffered logs, bounding reads for paginated Redis queries, and migrating agent tools to the correct API. I also reported the cost of scoring fully matched tool trajectories. Upstream merged a single-pass implementation for that case on 9 December. [Merged patches and the newer report](./CONTRIBUTION_HISTORY.md#mastra)

**Across upstreams.** The public record includes agent runtimes, evaluation infrastructure, developer tools, observability, and earlier work in scientific Python and creative coding. [Browse by organization, with PR outcomes](./CONTRIBUTION_HISTORY.md#organization-index)

### From the repair log

| Upstream | What changed |
| --- | --- |
| **OpenCode** | A broken pipe nested inside a transport error now uses the bounded retry path. The local reproduction recovered on attempt two. [Merged fix ↗](https://github.com/anomalyco/opencode/pull/56307) |
| **EleutherAI** | The MELA group listed Arabic twice and omitted Icelandic. I restored coverage of all ten language tasks. [Merged fix ↗](https://github.com/EleutherAI/lm-evaluation-harness/pull/4154) |

## On the workbench

- **Training across a restart.** I stopped a two-rank CPU run halfway and compared its next 15 losses with the uninterrupted run. All 15 matched bit for bit. [Checkpoint protocol and measurements](https://github.com/sdivyanshu90/build-your-own-distributed-training/blob/main/docs/CHECKPOINTING_AND_FAULT_TOLERANCE.md)
- **Model behavior under a microscope.** Where did two checkpoints begin to disagree, and how did the evaluator turn the answers into scores? [Neural Bisect](https://github.com/sdivyanshu90/neural-bisect) · [EvalForge](https://github.com/sdivyanshu90/EvalForge)

[Explore the contribution archive](./OPEN_SOURCE.md) &nbsp; / &nbsp; [Wind up the Name Machine](./assets/name-machine.svg)
