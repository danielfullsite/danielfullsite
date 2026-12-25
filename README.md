## Memora Checks

Find the questions your last RAG change broke. Compare two runs of the same retrieval questions, before and after a change to the index, embedding model, chunking or documents, and get each question that lost its expected source. Local, Python and Node.js, zero dependencies, no account, no model key.

```sh
pip install memora-checks && memora-checks --demo
```

- **[memora-checks](https://github.com/danielfullsite/memora-checks)** — the canonical repository: SDKs, CLI, examples, benchmark replay, issues and discussions
- [memora-action](https://github.com/danielfullsite/memora-action) — the GitHub Action that runs the check on every pull request
- [memora-core](https://github.com/danielfullsite/memora-core) — the reference gate implementation

The number behind it: on 623 BEIR queries, a reranker kept Recall@10 identical and still moved 191 first hits; 24 questions lost their last judged source in the top three. [Replay it offline](https://github.com/danielfullsite/memora-checks/tree/main/research/rank-v3).

Built by Daniel Ramonfaur · [memora.services](https://memora.services)
