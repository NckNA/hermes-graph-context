# Hermes Graph Context

**Research note — November 27, 2026 · Independent research · Preliminary results**

## Research question

Can a persistent, addressable external memory preserve useful context across long-running AI-agent workflows when accumulated knowledge greatly exceeds the model's active context window? We investigate whether stable addresses, typed graph links, state-dependent retrieval and validated experience improve evidence recovery and reliability under fixed token budgets, without changing model weights.

## Architecture

1. Store original evidence in an external payload store with stable node addresses and SHA-256 integrity checks.
2. Maintain a searchable index and typed, weighted relationships among knowledge, tool contracts, experience and evidence.
3. Identify relevant professional domains from task and current state, including an explicit unsupported-task outcome.
4. Assemble bounded context packets using canonical documentation, verified experience, skills and optional graph traversal.
5. Supply only the selected packet to the model; keep the source evidence available for subsequent requests.

The 3D specialist is an experimental testbed, not the primary research objective.

## Preliminary local benchmark

Snapshot: 653 addressable nodes, 5,563 graph edges, 2,009,840 tokens accounted for using the Qwen3.8 tokenizer. The configured active model context was 8,192 tokens. The external store is approximately 245 times larger than that window; this is **not** simultaneous model attention or an increase in native context length. Most stored tokens are raw animation evidence and indexes. All 653 nodes passed checksum-verified address reads.

The routing experiment used a frozen copy of the same corpus and 16 supported held-out tasks plus 8 unsupported tasks. The primary comparison below used task text and current state without validator hints or oracle domain labels. Flat retrieval used the same seed retriever and rendered evidence format, with the full system's per-task visible memory ceiling for supported tasks. Graph-edge ablation retained domain routing and disabled edge traversal.

| Metric (16 supported tasks) | Flat retrieval | Structured routing, no edge traversal | Full Hermes |
|---|---:|---:|---:|
| Exact relevant domain-set match | 5/16 | 15/16 | 15/16 |
| Macro domain F1 | 68.99% | 97.92% | 97.92% |
| Mean payload token-domain precision | 75.25% | 100% | 100% |
| Mean visible memory tokens | 2,282 | 2,334 | 2,338 |
| Mean retrieval time, one local run | 100 ms | 119 ms | 130 ms |

With validator information available to the full router, it selected the exact domain set on 16/16 supported tasks (flat retrieval: 5/16). Without validator hints, both structured configurations rejected all eight unsupported tasks. The flat baseline did not implement an abstention policy, so this is not a calibrated comparison of abstention.

Disabling graph traversal changed the selected address sets on only two of the 16 supported tasks and did not change domain F1. The current benchmark therefore supports the **combined structured routing and memory approach**, not an isolated causal advantage of graph edges. Domain relevance is not the same as evidence-level correctness or end-to-end task success. The benchmark is small, locally authored and not independently replicated.

## Proposed research with OpenAI API models

- Compare chronological truncation, lexical and semantic retrieval, structured addressable memory with edge traversal disabled, and the full graph mechanism.
- Match active memory budgets and model versions; freeze corpora and test on unseen tasks across multiple domains.
- Test delayed recall, session reopening, exact address retrieval, multi-hop dependencies, conflicting or updated evidence, and distracting content.
- Measure evidence-level precision/recall, verified downstream success, invalid actions, false success claims, tokens, cost and latency.
- Include at least 100 held-out instances, repeated trials, uncertainty estimates and negative findings.

No fine-tuning or model-weight access is required. Public research materials currently consist of this preliminary methods/results note. Implementation source, raw datasets and internal logs are not included. Sanitized supporting evidence and more detailed protocols may be provided as research progresses.

