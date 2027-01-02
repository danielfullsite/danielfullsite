## Independent developer study

Maintaining Rowfox, I am looking for 12 developers for a short, unassisted first-use study of three open-source tools. **If you have not tried Rowfox yet, [start with the study instructions](https://github.com/danielfullsite/rowfox/issues/53) before reading the example below.** Honest negative feedback is welcome; no star, endorsement, payment or private data required.

---

## [Rowfox · Spot the Swap](https://danielfullsite.github.io/rowfox/swap/)

**Two orders traded amounts. The total still matches. Can you find both in 10 seconds?**

[Play today's challenge](https://danielfullsite.github.io/rowfox/swap/) · [Check your own CSV](https://danielfullsite.github.io/rowfox/playground.html) · [View Rowfox on GitHub](https://github.com/danielfullsite/rowfox)

---

## [Memora Checks](https://github.com/danielfullsite/memora-checks)

**Which questions lost their source after your last search update?** Memora Checks compares two versions of a search or RAG system, question by question. It runs locally in Python and Node.js.

**“Can I return a sale item?”** In our fictional shop, the returns policy went from first place to missing from the top five. The [check on PR #16](https://github.com/danielfullsite/memora-demo/pull/16#issuecomment-8193435556) failed because the team had flagged that question. It also warned that the shipping policy dropped out for “Do you ship to Canada?”

**[See the 8/10 report](https://danielfullsite.github.io/memora-checks/try/#en/r1/5-1-10-0-2-0-0-0-2-10000-8000)** · [Try your own question](https://danielfullsite.github.io/memora-checks/try/#en/one) · [Set up every PR](https://danielfullsite.github.io/memora-checks/try/#en/pr)

[Ver reporte en español](https://danielfullsite.github.io/memora-checks/try/#es/r1/5-1-10-0-2-0-0-0-2-10000-8000) · [Probar una pregunta](https://danielfullsite.github.io/memora-checks/try/#es/one) · [Configurar cada PR](https://danielfullsite.github.io/memora-checks/try/#es/pr)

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
