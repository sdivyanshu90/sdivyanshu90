<img src="./assets/name-machine.svg" width="100%" alt="Divanshu Sharma’s Name Machine. A copper marble runs through my name twice. On the second lap a gate sticks and the marble takes the bypass to the bell.">

# Divanshu Sharma

I build and debug systems around language models. The second lap of the little machine above is my favorite. The gate sticks, and you finally get to see what the extra track is for.

[Portfolio](https://div90.vercel.app/) · [Résumé](./Divanshu_Resume.pdf) · [Open-source work](./OPEN_SOURCE.md)

## Stop a training run halfway

One of my projects is a distributed training loop built from PyTorch primitives. I wanted to know whether I could stop a run at step 15, restart it, and get exactly the same loss at step 16. Restoring the weights gets you only partway there. The optimizer, learning-rate schedule, random generators, and position in the data all have to agree on what happens next.

<img src="./assets/resume-comparator.svg" width="100%" alt="All 15 post-resume losses matched the uninterrupted run bit for bit in the two-rank CPU benchmark.">

In the two-rank CPU run, **all 15 losses after the restart matched bit for bit**. The detail I’d start with in the code is a tiny file called `_SUCCESS`. Rank zero writes it after every worker has finished saving. If a process dies mid-save, recovery can skip the unfinished checkpoint.

[Read the save protocol](https://github.com/sdivyanshu90/build-your-own-distributed-training/blob/main/docs/CHECKPOINTING_AND_FAULT_TOLERANCE.md) · [Inspect the benchmark records](https://github.com/sdivyanshu90/build-your-own-distributed-training/blob/main/benchmarks/results/20261014/resume.jsonl)

## Inside the other machines

**When the answer changes.** I built Neural Bisect to investigate where two checkpoints begin to disagree. EvalForge looks at the other end of the experiment, where an answer becomes a score. [Trace a regression](https://github.com/sdivyanshu90/neural-bisect) · [Inspect an evaluation](https://github.com/sdivyanshu90/EvalForge)

**When memory gets tight.** FromScratchQuant is where I work through what rounding a weight costs. Start with a full-precision model, compress its weights, and measure what the smaller representation changes. [Explore quantization](https://github.com/sdivyanshu90/FromScratchQuant)

**When a request leaves the model.** A gateway chooses where a request runs. A code interpreter decides what the resulting program can touch. I built both to work through those decisions in code. [Follow a request](https://github.com/sdivyanshu90/build-your-own-ai-gateway) · [Inspect the sandbox](https://github.com/sdivyanshu90/build-your-own-code-interpreter)

## Repairs in other people’s code

| What went wrong | Where the fix landed |
| --- | --- |
| The evaluation harness tried to open a cache before its parent directory existed. | [EleutherAI · cache initialization](https://github.com/EleutherAI/lm-evaluation-harness/pull/4047/files) |
| A logging transport flushed one batch at shutdown and left the rest in memory. | [Mastra · drain the queue](https://github.com/mastra-ai/mastra/pull/26174/files) |
| Model discovery returned the first page of a provider’s catalog and silently skipped the rest. | [Experiential · follow the next page](https://github.com/experientiallabs/experiential/pull/1056/files) |

[Browse the repair archive](./OPEN_SOURCE.md#restoration-records) · [See what I’m working on](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Asdivyanshu90)
