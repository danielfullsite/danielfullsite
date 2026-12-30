## [Memora Checks](https://github.com/danielfullsite/memora-checks)

**Which questions lost their source after your last search update?** Memora Checks compares two versions of a search or RAG system, question by question. It runs locally in Python and Node.js.

In a fictional shop, a change to the search rules broke **2 of 10 questions**. Customers asking about sale returns or shipping to Canada lost the page they needed. A separate edit to delivery times [kept all ten sources](https://github.com/danielfullsite/memora-demo/pull/2).

**[See the two failures](https://github.com/danielfullsite/memora-demo/pull/1#issuecomment-8161522363)** · [Try your own question without files](https://memora.services/try?utm_source=github#pair) · [Run it on pull requests](https://github.com/danielfullsite/memora-checks/blob/main/docs/guides/github-action.md)

If this helped you spot a regression, [star Memora Checks](https://github.com/danielfullsite/memora-checks) to find it again before your next release.

### Try the local demo

```sh
pip install memora-checks && memora-checks --demo
```

No account or model key needed for the demo.

### Reproduce the results

- [Public bug report](https://github.com/doobidoo/mcp-memory-service/issues/2427) · I used Memora Checks to compare hybrid search across versions. The maintainer reproduced the problem and [merged a fix](https://github.com/doobidoo/mcp-memory-service/pull/2429).
- [Corrected benchmark](https://github.com/danielfullsite/memora-checks/blob/main/research/rank-v4/README.md#correction-december-26-2026) · After removing ArguAna self-matches, 182 of 1,500 questions with a relevant result in the top three lost it after reranking. Another 386 gained one.

[Benchmark replays](https://github.com/danielfullsite/memora-checks/tree/main/research) · [Reference gate](https://github.com/danielfullsite/memora-core) · [Original Action](https://github.com/danielfullsite/memora-action)

Built by Daniel Ramonfaur · [memora.services](https://memora.services)
