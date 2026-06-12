# ⚙️ Adaptive Nano-Fabrication Swarm

[![CI](https://github.com/GALACTIC-UNION/adaptive-nano-fabrication-swarm/actions/workflows/ci.yml/badge.svg)](https://github.com/GALACTIC-UNION/adaptive-nano-fabrication-swarm/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue)](https://www.python.org/)

**Simulation and coordination framework for adaptive nano-scale fabrication processes** —
Part of the OCN GAIA-NANO domain.

---

## Overview

Adaptive Nano-Fabrication Swarm (ANFS) provides simulation tools and coordination
algorithms for nano-scale fabrication workflows. It models material assembly processes,
optimises deposition sequences, and interfaces with atomic force microscopy (AFM)
and scanning tunnelling microscopy (STM) control systems.

### Key Capabilities

| Capability | Description |
|---|---|
| **Process simulation** | Monte Carlo and molecular dynamics simulation of deposition processes |
| **Sequence optimisation** | Genetic algorithm-based optimisation of fabrication step ordering |
| **Instrument integration** | API adapters for AFM/STM controllers (Bruker, Oxford) |
| **Quality metrics** | Automated surface characterisation and defect detection |
| **Batch management** | Queue-based batch scheduling with priority and dependency resolution |

---

## Quick Start

```bash
git clone https://github.com/GALACTIC-UNION/adaptive-nano-fabrication-swarm.git
cd adaptive-nano-fabrication-swarm
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python src/simulation/run_montecarlo.py --config config/sim_params.example.yaml
```

## Project Structure

```
adaptive-nano-fabrication-swarm/
├── src/
│   ├── simulation/       # Monte Carlo and MD simulation engines
│   ├── optimisation/     # Fabrication sequence optimisers
│   ├── instruments/      # AFM/STM controller adapters
│   ├── quality/          # Surface characterisation and defect analysis
│   └── batch/            # Batch scheduling and queue management
├── docs/
│   ├── simulation-methods.md
│   ├── instrument-integration.md
│   └── optimisation-guide.md
├── tests/
├── config/
├── .github/workflows/ci.yml
├── requirements.txt
├── CONTRIBUTING.md
└── README.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
