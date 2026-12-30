## [Memora Checks](https://github.com/danielfullsite/memora-checks)

**Your search score went up. Which questions got worse?** In a [LanceDB upgrade on 300 public questions](https://github.com/danielfullsite/memora-checks/blob/main/examples/lancedb-upgrade/eight-losses.md), 282 questions found the right source in the top five, up from 278. Twelve gained a source and **eight lost one**. One paragraph fell from second to eighth.

**[Check one source today](https://memora.services/try?lang=en&utm_source=github#one)** · **[Comprobar una fuente en español](https://memora.services/try?lang=es&utm_source=github#one)**

You only need today's result. Use anonymous labels for the source you trust and the one your search returned. Choose **Save baseline**, keep the file private and [recheck after an update](https://memora.services/try?lang=en&utm_source=github#pair). No account or install.

¿Solo tienes el resultado de hoy? Usa alias para las fuentes, elige **Guardar referencia** y [repite la prueba cuando cambie tu buscador](https://memora.services/try?lang=es&utm_source=github#pair).

If the check helped, [star Memora Checks](https://github.com/danielfullsite/memora-checks) to find it again. If you got stuck, [tell us which step in English or Spanish](https://github.com/danielfullsite/memora-checks/issues/159). Leave out files, questions and IDs.

### See a pull request catch a regression

**“Can I return a sale item?”** In our fictional shop, the returns policy went from first place to missing from the top five. The [check on PR #16](https://github.com/danielfullsite/memora-demo/pull/16#issuecomment-8193435556) failed because the team had flagged that question. It also warned that the shipping policy dropped out for “Do you ship to Canada?”

**[See the 8/10 report](https://danielfullsite.github.io/memora-checks/try/#en/r1/5-1-10-0-2-0-0-0-2-10000-8000)** · [Compare two rankings](https://danielfullsite.github.io/memora-checks/try/#en/one) · [Set up every PR](https://danielfullsite.github.io/memora-checks/try/#en/pr)

[Ver reporte en español](https://danielfullsite.github.io/memora-checks/try/#es/r1/5-1-10-0-2-0-0-0-2-10000-8000) · [Comparar dos listas](https://danielfullsite.github.io/memora-checks/try/#es/one) · [Configurar cada PR](https://danielfullsite.github.io/memora-checks/try/#es/pr)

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
