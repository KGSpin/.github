# KGSpin

KGSpin turns documents into knowledge graphs from a declared schema. It is for knowledge graphs you need to count,
audit or rebuild: the same document gives the same graph, and every edge of the deterministic flows traces to its
sentence.

Its engine, kgspin-core, is a Python library, deterministic by default. You give it a document, a bundle and a flow;
it returns the entities and relationships it admitted, plus a ledger.
- **Bundle:** the schema of your domain, compiled.
- **Flow:** an ordered list of extraction steps.
- **Genre:** the declaration for a kind of document, such as a news article or an SEC filing.
- **Ledger:** the record of every decision the engine made and the evidence behind it.

**One schema, two ways to run it.** Six of the eight shipped flows (`fan_out_*`, `discovery_*`) are deterministic:
local models and bundle evidence only, no API key, and the same document, flow, bundle, genre and engine commit give
the same graph again. The two `agentic_*` flows give the same schema to an LLM of your choice; they need an API key
and vary from run to run. Use the deterministic flows where you need to know exactly what changed, and an agentic flow
where you can accept a different graph each run. The demo runs both on the same passages so you can compare.

Status: alpha. The API and the bundle format can still change between tagged commits.

## Start here

The demo in [kgspin-examples](https://github.com/kgspin/kgspin-examples) builds a knowledge graph from eight
Wikipedia passages, with no LLM, on CPU. You need git, [uv](https://docs.astral.sh/uv/) and Python 3.11 or newer.
Tested on macOS (Apple silicon). On Linux, the install and quickstart are checked on Ubuntu in CI, and parts of the
pipeline have run on cloud Linux machines. Linux should work but is untested end to end. Windows is not supported yet.

**Two commands, no clone:** the packages are on PyPI.

```bash
python -m venv .venv && . .venv/bin/activate
pip install kgspin
kgspin-quickstart --allow-model-download
```

`kgspin-quickstart` runs the `discovery_deep` flow on four Wikipedia passages with the 2WikiMultiHopQA example bundle:
CPU only, no LLM, no API key. The first run downloads the models (about 3.4 GB, once): the entity and relation models
from Hugging Face, and spaCy's English model from spaCy's GitHub releases (it is not on PyPI), so the machine needs to
reach both. The full demo below works from clones of the repositories.

**Fastest way:** paste `extract-demo/PROMPT.md` into a coding agent. It needs an LLM provider key in your environment
(in our runs its two LLM runs cost about USD 0.005 together). It sets everything up, runs two passages through both
pipelines twice, joins them on the entity they share, and fills a one-page dashboard. The default eight-passage
run, by hand:

```bash
git clone --branch v0.3.3 https://github.com/kgspin/kgspin-core.git
git clone --branch v0.1.1 https://github.com/kgspin/kgspin-errors.git
git clone --branch v0.59.1 https://github.com/kgspin/kgspin-interface.git
git clone --branch v0.2.2 https://github.com/kgspin/kgspin-blueprint.git
git clone --branch v0.1.1 https://github.com/kgspin/kgspin-loom.git
git clone https://github.com/kgspin/kgspin-examples.git
cd kgspin-core && uv sync && cd ..
cd kgspin-examples/extract-demo
PY=$PWD/../../kgspin-core/.venv/bin/python
BP=$PWD/../../kgspin-blueprint
$PY demo.py extract --python $PY --blueprint $BP --allow-model-download   # 1. build graph.json (first run downloads models)
$PY demo.py compare graph.saved.json graph.json                           # 2. the shipped graph vs yours: IDENTICAL
$PY demo.py score                                                         # 3. precision / recall / F1 (in-sample)
$PY demo.py show-edge 8e19dba7cb                                          # 4. one edge, its sentence, the span marked
```

What you will see:

- `extract` runs the `discovery_deep` and `fan_out_deep` flows in parallel and writes one graph, `graph.json`, and
  prints a sha256 of the graph's contents (not of the file's bytes, so `shasum graph.json` gives a different number;
  use `compare` to check two graphs). Downloading the models (about 3.4 GB) takes extra time on the first run; after that a run takes
  around a minute on an Apple M4 Pro, CPU only. The two runner processes use about 6.5 to 7 GB together.
- `compare` prints `IDENTICAL: same passages, entities and edges` when your graph matches the saved one.
- `score` prints precision, recall and F1, each labelled in-sample (training data). The passages come from the
  training split of 2WikiMultihopQA, so these numbers show how the demo works; they are not a benchmark result.
- `show-edge` prints one edge with the sentence it was read from and the span marked.

`--allow-model-download` fetches third-party model weights from their publishers on the first run. See "Models" in
the [kgspin-core](https://github.com/kgspin/kgspin-core) README.

**Then try it on your own documents.** The demo's `docs/` folder shows how to:
- run it on documents you supply, worked end to end on one public 10-K filing;
- score a graph against an answer key, with a sample key for eight public 10-K filings;
- run an agentic flow on the same passages with your own LLM key, and see that two runs differ;
- change one value in a bundle and see exactly which edges change.

## The repositories

| Repository | What it is | Open it if you want to |
|---|---|---|
| [kgspin-core](https://github.com/kgspin/kgspin-core) | The extraction engine. It holds no domain content; every domain word comes from the bundle. | run extraction on your own text |
| [kgspin-blueprint](https://github.com/kgspin/kgspin-blueprint) | The bundle schema with its field documentation, the language packs (word lists a bundle includes rather than writes), genres, pipelines and flows, the compiler, and example bundles (2WikiMultiHopQA and finance). | read, write or check a bundle |
| [kgspin-loom](https://github.com/kgspin/kgspin-loom) | Joins per-document knowledge graphs into one graph by the canonical entities they share. No LLM in the join. | combine graphs across documents |
| [kgspin-interface](https://github.com/kgspin/kgspin-interface) | The contract repo: every type, protocol and version constant that crosses a repo boundary. | write a plugin or import `kgspin_interface` |
| [kgspin-errors](https://github.com/kgspin/kgspin-errors) | Typed exception classes shared by the kgspin packages. | catch a specific kgspin failure |
| [kgspin-examples](https://github.com/kgspin/kgspin-examples) | Runnable examples. It holds one demo, `extract-demo/`: deterministic by default, an agentic flow on request, a sample answer key and docs for your own documents. | try KGSpin first |
| [kgspin-benchmark-results](https://github.com/kgspin/kgspin-benchmark-results) | Results of the KGSpin benchmarks: the method, the numbers and how to read them, the scripts to rebuild them, and one published graph. | check the measurements |

A bundle is a file intended to be driven by agentic workflows that you build for your own corpus. It is plain YAML, so
a change is reviewed like any other change. A linter checks a bundle against the schema,
and the compiler runs its own checks and refuses a bundle it cannot compile, naming the field. The engine loads the
compiled form, `bundle.json`; the same YAML and packs always compile to the same bytes.

The packages are on PyPI. Install `kgspin` (`pip install kgspin`, or `pip install "kgspin[loom]"` to join graphs): it
brings in the engine, its shared types and errors, and the bundles. Install a single package only when you need just
that part. You need Python 3.11 or newer, on macOS or Linux. To work from source, each README has a section on working
from a clone.

## Results

The benchmark method, the result tables, how to read them and the scripts to rebuild them are in
[kgspin-benchmark-results](https://github.com/kgspin/kgspin-benchmark-results). Its code and text are Apache-2.0;
the published graph in `2wiki-llm-under-schema/graph/` is CC BY-SA 4.0.

## Where this is going

Priorities, not commitments. No dates.

### What we're building

1. **One name, one type per document.** Today the same name can be typed two ways in one document.
2. **Better entity models per domain,** so KGSpin deterministic misses and mistypes fewer names.
3. **Long documents, faster and cheaper.** Extract only where the facts are.
4. **Time on every triple.** "Was", "is", "since", "as of". Today a triple has no temporal qualifier, so a former CEO
   and a named successor both read as current.
5. **Hardening for high-security workloads:** local and edge execution for all pipelines, encryption at rest and in
   transit, and fine-grained access control for people and AI agents.

Later: bundles for new domains.

### Where we want your help

- **Run it on your own documents** and tell us which pipeline fits your job.
- **Tell us what the bundle contract can't express** for your domain. One schema that any executor can run only
  becomes a standard if it holds up outside our examples.
- **Test where determinism is good enough:** audit, regression tests, offline use.
- **Benchmark where a schema pays with LLMs:** counting, joins, multi-hop questions, agent memory. Long documents
  first.

Open an issue with what you find. Results from your own documents are the most useful thing you can send.

## Contributing

Bug reports, documentation fixes and pull requests are welcome. Each code repository has a `CONTRIBUTING.md`; for example,
[kgspin-core's](https://github.com/kgspin/kgspin-core/blob/main/CONTRIBUTING.md). Every commit must be signed off
under the Developer Certificate of Origin (`git commit -s`); there is no contributor licence agreement. Open an issue
in the repository the change belongs to.

## Security

Please do not open a public issue for a suspected vulnerability. Report it privately to security@kgspin.pro, and see
the `SECURITY.md` in the affected repository.

## Licence and contact

Copyright 2026 Pireno, LLC. Licensed under the Apache License, Version 2.0; see `LICENSE` and `NOTICE` in each
repository. The example passages the `kgspin` package ships are CC BY-SA 4.0 (their `NOTICE` names the source), so
that package is `Apache-2.0 AND CC-BY-SA-4.0`. Model weights are not part of the distribution and are under their own
licences.

General questions: info@kgspin.pro. Security reports: security@kgspin.pro.
