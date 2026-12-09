![Two hillside observatories pointing toward the same constellation.](./observatory.svg)

# The Twin Observatory

Both telescopes are pointed at the same patch of sky. If the drawings come back different, I want to know whether the lens changed or the person counting stars used a different rule.

That gives me two places to start when a model’s score moves. **Neural Bisect** follows a behavioral change between checkpoints. **EvalForge** lets me inspect the evaluation that produced the score.

[Compare the checkpoints](https://github.com/sdivyanshu90/neural-bisect) · [Inspect the scoring machinery](https://github.com/sdivyanshu90/EvalForge)

**Downstairs in the instrument shop** I keep two more experiments. One measures what gets lost when weights are compressed. The other follows a PyTorch training run across devices and through a restart. [Quantization from scratch](https://github.com/sdivyanshu90/FromScratchQuant) · [Distributed training](https://github.com/sdivyanshu90/build-your-own-distributed-training)

[See how I restored Icelandic to MELA](https://github.com/EleutherAI/lm-evaluation-harness/pull/4154) · [← Profile](../README.md) · [Stay aboard for Low Tide Works →](./salvage.md)
