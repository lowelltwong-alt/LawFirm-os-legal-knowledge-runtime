# LawFirm OS Legal Knowledge Runtime

[![CI](https://github.com/lowelltwong-alt/LawFirm-os-legal-knowledge-runtime/actions/workflows/ci.yml/badge.svg)](https://github.com/lowelltwong-alt/LawFirm-os-legal-knowledge-runtime/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
![Synthetic data only](https://img.shields.io/badge/data-synthetic%20only-success)

**Before an AI system reads a legal document, something has to decide whether it is allowed to, and afterwards something has to prove what it was shown. This runtime does both.**

Retrieval is where legal AI quietly goes wrong. A privileged file gets indexed, a stale draft is quoted as current, or an answer arrives with no record of which passages produced it. This repository is a small, local runtime that sits in front of retrieval and treats those as checks to pass, not habits to hope for.

It does two things:

1. **Ingestion preflight.** Given a manifest describing a set of documents, it checks the set against pinned contracts (data origin, confidentiality and privilege labels, source location, and that no raw document text is embedded) and says which indexes the documents may enter. Anything that fails is refused with a reason.
2. **Context bundle assembly.** It assembles the context for a task, such as a contract review, into a bundle that keeps provenance, authority level, scope, and review status attached to every piece, and hashes the result.

Every run appends to a local ledger and writes an evidence packet, so a reviewer can see afterwards exactly what was accepted and why.

Everything here is synthetic. There are no model calls, no document-management connector, no vector or graph database, and no network services. The package has no runtime dependencies.

## Run it

Requires Python 3.11 or newer and git. The contracts this runtime checks against live in a sibling repository, so clone both side by side.

```bash
git clone https://github.com/lowelltwong-alt/LawFirm-os-semantic-substrate.git
git clone https://github.com/lowelltwong-alt/LawFirm-os-legal-knowledge-runtime.git
cd LawFirm-os-legal-knowledge-runtime
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
python -m pip install -e ".[dev]"
```

Check a synthetic document set before indexing:

```bash
python -m lawfirm_os_legal_knowledge ingest-preflight \
  --manifest examples/synthetic_legal_document_ingestion_manifest.json \
  --substrate ../LawFirm-os-semantic-substrate \
  --out-dir .lawfirm-os-legal-knowledge/runs \
  --stdout json
```

```json
{
  "status": "accepted",
  "accepted": true,
  "manifest_id": "lkim-synthetic-0001",
  "document_count": 1,
  "permitted_indexes": ["document_tree", "lexical", "metadata"],
  "warnings": [],
  "failures": [],
  "evidence_packet_hash": "sha256:..."
}
```

Then assemble a context bundle for a contract review:

```bash
python -m lawfirm_os_legal_knowledge assemble-bundle \
  --manifest examples/synthetic_legal_document_ingestion_manifest.json \
  --bundle-type contract_review_context.v1 \
  --out-dir .lawfirm-os-legal-knowledge/runs \
  --stdout json
```

The output names the bundle, its retrieval trace, the ledger file, and the evidence packet with its hash. Open the files under `.lawfirm-os-legal-knowledge/runs/` to see what was recorded.

Run the tests:

```bash
python scripts/run_full_pytest.py
```

Use this wrapper, not `pytest` directly. Direct pytest invocation is blocked by `config/validation-runtime-policy.yaml` so local and agent validation always gets the required 3600 second timeout ceiling.

## How it is organized

```text
src/lawfirm_os_legal_knowledge/
  ingestion.py            preflight checks for a document manifest
  document_integrity.py   hash comparison and checks that required terms survive a rewrite
  bundle.py               context bundle assembly
  grounding.py            emits hashed source and passage references
  evidence.py             ledger and evidence packet writing
  evals.py                grades retrieval results against a synthetic expected set
  ports.py                interfaces for index and bundle stores (no provider is bundled)
  contracts.py            loading the pinned contracts from the substrate
  safety.py               scans retrieved text for prompt injection and oversized raw payloads
  cli.py                  the two commands above
examples/                 synthetic manifests and an evaluation case
tests/                    the test suite
contracts.lock.json       the exact contract version this runtime is pinned to
```

## Where this fits

This is one of seven repositories that together sketch an operating system for a law firm that uses AI under supervision. Each one runs on its own with synthetic data.

| Repository | What it does |
| --- | --- |
| [LawFirm-os-semantic-substrate](https://github.com/lowelltwong-alt/LawFirm-os-semantic-substrate) | The shared contracts: schemas, vocabularies, and governance rules the others pin to |
| [LawFirm-os-intake](https://github.com/lowelltwong-alt/LawFirm-os-intake) | Reads a new case package and prepares a budget proposal for human review |
| [LawFirm-os-orchestrator](https://github.com/lowelltwong-alt/LawFirm-os-orchestrator) | Runs gated AI workflows and writes an evidence packet for every run |
| [LawFirm-os-legal-knowledge-runtime](https://github.com/lowelltwong-alt/LawFirm-os-legal-knowledge-runtime) | Checks documents before indexing and assembles context bundles with provenance |
| [LawFirm-os-exceptions-lake-runtime](https://github.com/lowelltwong-alt/LawFirm-os-exceptions-lake-runtime) | Stores the moments a workflow fails or escalates, as evidence that can be trusted |
| [LawFirm-os-skills-registry](https://github.com/lowelltwong-alt/LawFirm-os-skills-registry) | Screens agent skills for security problems before they can be installed |
| [law-firm-digital-twin](https://github.com/lowelltwong-alt/law-firm-digital-twin) | Simulates a traditional firm and an AI-first firm on the same lawsuit, blind |

In short:

```text
Semantic Substrate        -> legal knowledge contracts and boundary doctrine
Legal Knowledge Runtime   -> document ingestion, indexes, retrieval plans, context bundles
Orchestrator              -> calls this runtime as a bounded tool
Exception Lake Runtime    -> stores retrieval trace/evidence events, not full document payloads
Skills Registry           -> reusable legal-knowledge expertise as skills
```

## Intake Context Bundle Review

This repo carries a candidate-only intake context-bundle review docket at `registry/intake-context-bundle-review-registry.json`, with narrative guidance in `docs/INTAKE_CONTEXT_BUNDLE_REVIEW.md` and deterministic validation in `scripts/validate_intake_context_bundle_review.py`.

The docket reviews how `LawFirm-os-intake` should hand source refs, passage refs, claim refs, retrieval traces, L&E party/entity/relationship signals, budget-driver context, and missing-info blockers to Legal Knowledge Runtime. It does not authorize real data, raw payload storage, production connectors, canonical schema or taxonomy creation, legal truth, budget approval, or matter opening.

## Non-claims

- No real client data path.
- No real matter data path.
- No production DMS connector.
- No provider-specific vector or graph database.
- No Semantic Substrate writes.
- No legal finality without human review.

## Governance Dependency-Map Mirror

This repo carries `.ai/control/governance-dependency-map-mirror.json` as a local mirror of the upstream governance dependency map in `LawFirm-os-semantic-substrate/registry/governance-dependency-map.json`.

If governance-facing legal-knowledge-runtime files change, check the upstream governance dependency map and update the local mirror, AI work router, AI table of contents, README, validator, and tests when affected. The mirror is downstream enforcement only; it cannot override Semantic Substrate governance, define canonical schemas or registries, treat retrieval/model output as legal truth, store raw legal payloads, or authorize production automation.

## Context Quality Doctrine Dependency

- Legal Knowledge Runtime assembles Legal Context Bundles under Semantic Substrate contracts, including `../LawFirm-os-semantic-substrate/governance/CONTEXT_QUALITY_DOCTRINE.md`.
- It may calculate context-quality and uncertainty metrics only when definitions exist in Semantic Substrate.
- It must not promote institutional knowledge to canon.
- It must preserve provenance, authority level, scope, review status, stale-after policy, and bundle hashes.
- Shannon/entropy metrics are measurement tools, not legal-truth claims.
