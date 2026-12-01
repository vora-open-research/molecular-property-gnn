# Structure-Aware Evaluation of Graph and Classical Models for Aqueous Solubility Prediction on ESOL

## Project overview

`molecular-property-gnn` is a [Vora Open Research](https://github.com/vora-open-research)
project investigating aqueous solubility prediction on the Delaney ESOL dataset.
The planned study compares graph neural networks (GNNs) with descriptor- and
fingerprint-based baselines under a shared, structure-aware evaluation protocol.

The primary protocol combines Bemis-Murcko scaffold grouping with
fingerprint-similarity groups for molecules with empty scaffolds.

See [research questions and hypotheses](docs/research_questions.md) for the accepted
research framing and unresolved statistical-design decisions.

## Research status

**Pre-results.** Dataset validation, structural diagnostics, and a CPU-based split
generator are implemented. Synthetic tests cover the split generator. The real
ESOL split and comparative model results are pending.

## Dataset source

The Delaney ESOL aqueous-solubility dataset is obtained separately from the
repository.

- **Dataset file:** `data/raw/ESOL_delaney-processed.csv`.
- **Molecular records:** 1,128; this is a record count, not a unique-structure count.
- **Structure field:** `smiles`.
- **Target:** measured log aqueous solubility, `logS = log10(S / (mol/L))`, where
  `S` is aqueous solubility. The exact target column is
  `measured log solubility in mols per litre`.
- **Download source (owner-provided):**
  [GLambard/Molecules_Dataset_Collection — ESOL_delaney-processed.csv](https://github.com/GLambard/Molecules_Dataset_Collection/blob/master/originals/ESOL_delaney-processed.csv).
- **Original reference:** Delaney, J. S. (2004). *ESOL: Estimating Aqueous
  Solubility Directly from Molecular Structure*. Journal of Chemical Information
  and Computer Sciences, 44(3), 1000–1005.
  [DOI: 10.1021/ci034243x](https://doi.org/10.1021/ci034243x).

The download source above was supplied by the owner; its upstream revision and
byte-for-byte correspondence with the local CSV have not been independently
verified. See [dataset documentation](docs/dataset.md) for the recorded local
checksum, validation findings, provenance limitations, and redistribution caveats.

## Repository structure

```text
molecular-property-gnn/
├── README.md                      # Project overview and usage
├── pyproject.toml                 # Dependencies and tool configuration
├── uv.lock                        # Locked dependency resolution
├── .gitignore                     # Local data, environment, and artifact exclusions
├── docs/
│   ├── dataset.md                 # Dataset contract, provenance, and limitations
│   ├── primary_split.md           # Accepted primary split specification
│   └── research_questions.md      # Accepted research questions and hypotheses
├── src/
│   └── data/
│       ├── audit.py               # Dataset validation and initial audit
│       ├── structural_audit.py    # Label-blind molecular structure audit
│       ├── acyclic_diagnostic.py  # Acyclic similarity diagnostics
│       └── hybrid_split.py        # CPU-based candidate split generator
└── tests/                         # Synthetic validation and structural tests
```

## Setup and use

Run from the repository root in WSL/Linux with Python 3.12 and
[uv](https://docs.astral.sh/uv/):

```bash
uv sync --extra dev --locked
.venv/bin/python -m pytest
.venv/bin/python -m ruff check .
.venv/bin/python -m ruff format --check .
```

To run the audit, create `data/raw/` and place the CSV at the dataset path above.
The audit reads the supplied file and prints its findings to standard output.

```bash
.venv/bin/python -m src.data.audit data/raw/ESOL_delaney-processed.csv
```

The report uses JSON. Exit codes are `0` for passing
content checks, `1` for reported content problems, and `2` for unreadable input or
schema/CSV errors. Whitespace and duplicates are reported findings, not automatic
failures. A pass indicates only that the documented validation checks succeeded.

See [dataset documentation](docs/dataset.md) for exact columns, target definition,
provenance, validation rules, initial findings, and limitations.

## Primary structural split

See [the accepted primary split contract](docs/primary_split.md) for identity rules,
typed Murcko groups, acyclic similarity-connected components, the deterministic
allocator, artifact schemas, and the procedural test seal.

For pairs of empty-scaffold molecules, the generator uses fixed Morgan radius-2
sparse count fingerprints and a project-specific inclusive Tanimoto threshold of
0.70. Construction uses molecular structures and identifiers. The generator
writes an unsealed candidate requiring owner acceptance.

The documented ESOL split command requires separate real-data execution approval.

## Provenance and licensing

Chathuranga Sudusinghe started the project in the
[original research repository](https://github.com/chathuranga-sudusinghe/molecular-property-gnn).

For the Vora migration, Codex exported the selected source, tests, and
documentation and updated `README.md`, `AGENTS.md`, and `.gitignore`. Claude
provided AI feedback on the planned study and reviewed the agent instructions
and ignore rules. Chathuranga Sudusinghe checked the local Git setup and, as
Owner, reviewed and accepted the public-facing wording for this snapshot.
Scientific conclusions require qualified independent human review.

Copyright © 2026 Chathuranga Sudusinghe. The [Apache License 2.0](LICENSE)
applies to the project's original source code, synthetic tests, and original
documentation that Chathuranga Sudusinghe has the rights to license. The grant
excludes the ESOL dataset, record-level audit content, and third-party materials.
See the [dataset documentation](docs/dataset.md#provenance) for dataset provenance
and redistribution limitations.
