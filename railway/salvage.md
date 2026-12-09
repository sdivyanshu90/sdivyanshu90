![Harbor cranes lowering their hooks at Low Tide Works. A small whale surfaces behind them.](./salvage.svg)

# Low Tide Works

Two things the night crew fished out. Both had gone missing after a perfectly successful first batch.

**Three log entries.** Mastra’s Upstash transport flushed one batch when it shut down. With five entries buffered and a batch size of two, a successful write still left three behind. My regression test waits for shutdown and checks that all five made it into storage. [Read the merged patch](https://github.com/mastra-ai/mastra/pull/26174/files)

**The rest of a model catalog.** A provider returned a page of models and a way to ask for the next one. Discovery stopped at the first page. I fixed the pagination so callers could see the whole catalog. [Follow the fix upstream](https://github.com/experientiallabs/experiential/pull/1056/files)

[More Mastra contributions](../CONTRIBUTION_HISTORY.md#mastra) · [Browse the repair ledger](../OPEN_SOURCE.md) · [Return to the profile →](../README.md)
