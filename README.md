[![Divanshu Sharma. Three merged patches pressed into a rotating record. Listen to the 21-second recording.](./assets/three-merged-patches.svg)](https://raw.githubusercontent.com/sdivyanshu90/sdivyanshu90/main/assets/three-merged-patches.wav)

**[▶ Listen to the record · 21 seconds](https://raw.githubusercontent.com/sdivyanshu90/sdivyanshu90/main/assets/three-merged-patches.wav)** &nbsp; · &nbsp; [Portfolio](https://div90.vercel.app/) &nbsp; · &nbsp; [Résumé](./Divanshu_Resume.pdf)

I’m **Divanshu Sharma**. I build and debug systems around language models. This is what three of my upstream fixes sound like when you give every changed line a note.

## Liner notes

Read the record from the outside in. Each stroke is one line of a merged diff, including the tests. Cream adds a line. Vermilion takes one away. In the recording, longer lines climb a pentatonic scale, additions ring out, and deletions land an octave lower with a soft thud.

| Cue | What you’re hearing | Open the score |
| --- | --- | --- |
| **0:00** | **The missing directory.** Request caching assumed the parent directory already existed. One added line in the implementation creates the path. Ten more in the test keep it honest. | [EleutherAI · +11 / −2](https://github.com/EleutherAI/lm-evaluation-harness/pull/4047/files) |
| **0:02** | **The last flush.** A logging transport shut down after writing one batch. The test puts five entries in a queue that drains two at a time. Listen for the lone deletion near the end of this phrase. | [Mastra · +31 / −1](https://github.com/mastra-ai/mastra/pull/26174/files) |
| **0:06** | **The second page.** Model discovery stopped after one page of a provider’s catalog. The long final passage is the test file for the pagination fix. | [Experiential · +127 / −10](https://github.com/experientiallabs/experiential/pull/1056/files) |

## On my workbench

**Two checkpoints give different answers to the same prompt.** I built Neural Bisect to investigate where the change begins. EvalForge takes the opposite end of the question and inspects how an answer becomes a score. [Neural Bisect](https://github.com/sdivyanshu90/neural-bisect) · [EvalForge](https://github.com/sdivyanshu90/EvalForge)

**A training job stops halfway.** My distributed PyTorch trainer saves the optimizer, random state, and data position alongside the weights. The checkpoint notes include the losses from both the interrupted run and its uninterrupted twin. [Read the save protocol and measurements](https://github.com/sdivyanshu90/build-your-own-distributed-training/blob/main/docs/CHECKPOINTING_AND_FAULT_TOLERANCE.md)

**Three more builds** · [Quantizing weights from scratch](https://github.com/sdivyanshu90/FromScratchQuant) · [Routing model requests](https://github.com/sdivyanshu90/build-your-own-ai-gateway) · [Running generated code](https://github.com/sdivyanshu90/build-your-own-code-interpreter)

[Browse my upstream contributions](./OPEN_SOURCE.md) · [Wind up the name machine](./assets/name-machine.svg)
