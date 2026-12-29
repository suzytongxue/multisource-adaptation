# The price of adaptation in classification with multiple sources

**Zi-Yao Su** · Preprint v1 · 29 December 2026

[Paper overview](https://suzytongxue.github.io/multisource-adaptation/) · [Full text](https://suzytongxue.github.io/multisource-adaptation/paper.html) · [PDF, 43 pages](multisource-adaptation-v1.pdf) · [One-page guide](selected-results.pdf) · [Plain-text results](results.txt) · [中文导读](https://suzytongxue.github.io/multisource-adaptation/zh.html)

## What does it cost to learn without knowing which sources are informative?

Consider multisource transfer learning for binary classification. Each of $N$ sources supplies $n$ labeled examples. A classifier in a countable class of VC dimension $d$ minimizes risk on all sources and on the target. The learner knows the source of every observation. It may have no information about which sources preserve a given fraction of the target excess risk.

A single data-driven learning rule attains, up to universal constants, the minimax rate of a learner given the list of source guarantees without knowing their assignment. An oracle that also knows the assignment can do better.

For expected excess risk with no labeled target data, the worst-case ratio of the list-only minimax risk to the oracle risk over all admissible lists has order

$$
\max\{1,(N/d)^{1/4}\}.
$$

For $d\le N$, this order is attained when $k\asymp\sqrt{Nd}$ sources guarantee at least half the target excess risk and the remaining guarantees are zero. The learning rule does not need to know $k$. It also handles labeled target data, guarantees that vary with the target gap and high-probability bounds.

## Where to find a result

| Question | Statement | Proof or discussion |
|---|---|---|
| Can one rule adapt to every admissible list? | [Theorem 2.1, p. 9](https://suzytongxue.github.io/multisource-adaptation/paper.html#theorem-2-1) | [Four tests](https://suzytongxue.github.io/multisource-adaptation/paper.html#equation-3-2), [upper bounds](https://suzytongxue.github.io/multisource-adaptation/paper.html#section-7), [lower bounds](https://suzytongxue.github.io/multisource-adaptation/paper.html#section-8) |
| How much is knowing the assignment worth? | [Theorem 2.2, p. 10](https://suzytongxue.github.io/multisource-adaptation/paper.html#theorem-2-2) | [Section 9](https://suzytongxue.github.io/multisource-adaptation/paper.html#section-9) |
| What is the minimax rate with k informative sources? | [Corollary 2.1, p. 11](https://suzytongxue.github.io/multisource-adaptation/paper.html#corollary-2-1) | [Proof](https://suzytongxue.github.io/multisource-adaptation/paper.html#proof-1) |
| When does pooling fail for VC dimension one? | [Proposition 2.1, p. 12](https://suzytongxue.github.io/multisource-adaptation/paper.html#proposition-2-1) | [Appendix A](https://suzytongxue.github.io/multisource-adaptation/paper.html#appendix-A) |
| Which adaptation questions from multitask learning are covered? | [Remark B.4, pp. 39–40](https://suzytongxue.github.io/multisource-adaptation/paper.html#remark-B-4) | [Further comparisons](https://suzytongxue.github.io/multisource-adaptation/paper.html#appendix-B) |

The results concern equal source sample sizes and the case of Bernstein class exponent zero. The general problem with a positive exponent remains open here. The risk bounds do not establish computational efficiency.

## Citation

Su, Zi-Yao (2026). *The price of adaptation in classification with multiple sources*. Preprint, version 1. https://suzytongxue.github.io/multisource-adaptation/

[BibTeX](citation.bib) · [RIS](citation.ris) · [CSL-JSON](citation.json) · [CFF](CITATION.cff) · [SHA-256 checksums](SHA256SUMS.txt)

The PDF is the reference version for typesetting and page numbers. The HTML edition contains the definitions, results, proofs, appendices and references. The article’s AI statement is on [page 41](https://suzytongxue.github.io/multisource-adaptation/paper.html#ai-statement).

> The author used ChatGPT, Codex, and Google Gemini in preparing this manuscript. The author takes full responsibility for its content.
