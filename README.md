<img src="./assets/shared-frame.svg" width="100%" alt="Divanshu Sharma · AI systems engineering. One encoded event fans out to 64 viewers.">

I build and debug the systems around language models. My open-source work focuses on what happens as more people watch an agent run, its history grows, or an evaluation quietly drops a task.

[Portfolio](https://div90.vercel.app/) · [Résumé](./Divanshu_Resume.pdf) · [Merged contributions on GitHub](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Asdivyanshu90)

## Selected upstream work

### Laminar · Encode once, share across viewers

When 64 viewers watch the same live trace, they all need the same event bytes. I changed the Rust backend to encode each broadcast once and share its immutable frame across local connections.

| Local fan-out benchmark | Before | After |
| --- | ---: | ---: |
| Dispatch and encode time | 667 ms | **19 ms** |
| Peak resident memory | 66.7 MiB | **4.3 MiB** |

Medians across three local runs with 64 receivers and 25 broadcasts of a 256 KiB payload. The regression test checks that two receivers share an allocation. [Merged Laminar PR #2838](https://github.com/lmnr-ai/lmnr/pull/2838)

### Rowboat · Walk agent history without moving the queue

The retention sweep removed each visited ID from the front of an array. I replaced that operation with an index, preserving traversal order as child references are appended. At **100,000 references**, median sweep time fell from **602.32 ms to 29.34 ms** across 11 isolated Node.js runs with a stub session repository and an empty turn-file tree. [Merged Rowboat PR #1483](https://github.com/rowboatlabs/rowboat/pull/1483)

### Correctness across the agent stack

- **Mastra.** Asking for one unfiltered page of Upstash logs used to fetch the entire Redis list. The transport now reads just the requested range. [Merged PR #26173](https://github.com/mastra-ai/mastra/pull/26173)
- **OpenCode.** A broken pipe could end a request on the first attempt. I fixed the retry classifier to recognize nested transport errors. In the local reproduction, the client recovered on attempt two. [Merged PR #56307](https://github.com/anomalyco/opencode/pull/56307)
- **EleutherAI.** Two FLAN RTE prompts shared a task identifier. I restored the missing identifier and added a check that all nine names are unique. [Merged PR #4156](https://github.com/EleutherAI/lm-evaluation-harness/pull/4156)

## Systems I built

**AI Gateway.** Choose when a streaming provider disconnects and follow the result through my router. [Before the first chunk](./early.md) · [After the first chunk](./late.md)

**Distributed training.** I stopped a two-rank CPU run halfway, restored it, and compared the next 15 losses with the uninterrupted run. All 15 matched bit for bit. [Checkpoint protocol and measurements](https://github.com/sdivyanshu90/build-your-own-distributed-training/blob/main/docs/CHECKPOINTING_AND_FAULT_TOLERANCE.md)

**Evaluation and debugging.** EvalForge inspects how an answer becomes a score. Neural Bisect investigates where two checkpoints begin to disagree. [EvalForge](https://github.com/sdivyanshu90/EvalForge) · [Neural Bisect](https://github.com/sdivyanshu90/neural-bisect)

[Contribution archive](./OPEN_SOURCE.md) · [Wind up the Name Machine](./assets/name-machine.svg)
