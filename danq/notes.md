# Proteina-Complexa
> https://github.com/NVIDIA-Digital-Bio/Proteina-Complexa · started 2026-06-22

## Session: 2026-06-22 — Overview

**Proteina-Complexa** is NVIDIA's generative AI system for protein complex design (ICLR 2026 Oral).The core idea is generating novel protein binders using two unified paradigms:
- Flow-matching generation — de novo generation of binder proteins against a target
- Test-time optimization (search) — using structure prediction models (AF2, RF3) as reward signals to guide inference

**What it can design**

| Mode | What it does |
|------|-------------|
| `binder` | Protein binders to a target protein |
| `ligand_binder` | Proteins that bind a small-molecule ligand |
| `ame` | Scaffold an active motif near a ligand (enzyme-like) |
| `motif` | Graft a functional motif into a de novo scaffold |

**Pipeline**

```
complexa design <pipeline>
  └── generate   (flow matching + beam search / MCTS / FK steering)
  └── filter     (reward scores: clash, shape complementarity)
  └── evaluate   (refold with AF2 / RF3 / ESMFold)
  └── analyze    (interface pAE, scRMSD, success rates, diversity)
```

**Tech stack**

- PyTorch Lightning + Hydra configs
- community models: ColabFold/AF2, RoseTTAFold3, ESMFold, ProteinMPNN, 
- LigandMPNN (community models) 
- `complexa` CLI with 10+ subcommands

**Important directories**

| Path | What's there |
|------|-------------|
| `src/proteinfoundation/` | Core Python package — model, search, rewards, eval, CLI |
| `configs/` | Hydra YAMLs; `search_*_local_pipeline.yaml` are the main entry points |
| `community_models/` | Vendored AF2 (ColabDesign), ProteinMPNN, LigandMPNN, OpenFold |
| `docs/` | Guides: inference, config, metrics, sweeps, training |
| `assets/target_data/` | Pre-built target structures for all four modes |

At v1.1.0, wet-lab validated across multiple protein targets.

## Session: 2026-06-22 — Repo Structure

```
Proteina-Complexa/
├── src/proteinfoundation/       # main package
│   ├── cli/                     # complexa CLI entry point
│   ├── flow_matching/           # flow matching model
│   ├── nn/                      # neural net architectures
│   ├── partial_autoencoder/     # latent space AE
│   ├── search/                  # beam, MCTS, FK steering, best-of-N
│   ├── rewards/                 # AF2, RF3, TMOL reward models
│   ├── datasets/                # data loaders + atomworks integration
│   ├── evaluation/              # per-sample metrics (binder, motif, monomer)
│   ├── result_analysis/         # aggregate analysis + diversity
│   ├── utils/                   # shared utilities
│   └── proteina.py              # core Lightning module
│
├── configs/                     # Hydra YAMLs
│   ├── search_*_local_pipeline.yaml   # ← main entry points (one per mode)
│   ├── pipeline/{binder,ligand_binder,ame,motif,monomer}/
│   ├── nn/, nn_ae/              # model architecture configs
│   ├── targets/                 # target protein/ligand dicts
│   ├── design_tasks/            # AME + motif task dicts
│   └── sweeps/                  # parameter sweep configs
│
├── community_models/            # vendored: ColabDesign, ProteinMPNN, LigandMPNN, OpenFold
├── assets/
│   ├── target_data/             # pre-built target PDBs (binder, ligand, AME, BindCraft)
│   └── data/                    # training dataset ID lists (PDB, PLINDER, Teddymer)
├── script_utils/                # standalone data prep, analysis, visualization scripts
├── docs/                        # guides: inference, config, metrics, sweeps, training
└── env/                         # UV env build script + Docker
```
