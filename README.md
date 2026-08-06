# AutoDistiller-SLM

**Automated Knowledge Distillation Pipeline for Domain-Specific Small Language Models**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![CI/CD](https://github.com/ksjpswaroop/autodistiller-slm/actions/workflows/ci.yml/badge.svg)](https://github.com/ksjpswaroop/autodistiller-slm/actions)
[![Status](https://img.shields.io/badge/status-development-green)]()

---

## 🎯 Vision

AutoDistiller-SLM democratizes access to specialized AI by enabling developers, researchers, and enterprises to create production-ready domain-specific small language models (SLMs) through an intuitive GUI—no deep ML expertise required.

**Key Value Proposition:** Go from domain documents to deployable SLM (0.5B-8B parameters) in hours, not weeks.

---

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/ksjpswaroop/autodistiller-slm.git
cd autodistiller-slm

# Install dependencies
pip install -e ".[dev]"

# Install Unsloth for 2x speedup (recommended)
pip install "unsloth[latest]"
```

### Basic Usage

Run knowledge distillation with default settings:

```bash
python examples/distill_example.py \
  --teacher-model Qwen/Qwen3-32B \
  --student-model Qwen/Qwen2.5-1.5B \
  --dataset tatsu-lab/alpaca \
  --output-dir ./output
```

For more examples and advanced usage, see [examples/README.md](./examples/README.md).

---

## 🗂️ Repository Structure

```
autodistiller-slm/
├── docs/                    # Documentation
│   ├── ANALYSIS_REPORT.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── PRD.md
│   └── README.md
├── src/autodistiller/       # Core Python package
│   ├── __init__.py
│   ├── models/              # Model wrappers (teacher, student)
│   │   ├── __init__.py
│   │   └── model_loader.py
│   ├── distillation/        # Knowledge distillation engine
│   │   ├── __init__.py
│   │   └── engine.py
│   ├── unsloth_wrapper/     # Unsloth optimization
│   │   ├── __init__.py
│   │   └── optimizer.py
│   └── data/                # Dataset handling
│       ├── __init__.py
│       └── dataloader.py
├── examples/                # Example scripts
│   ├── README.md
│   └── distill_example.py
├── tests/                   # Test suite
│   ├── __init__.py
│   ├── conftest.py
│   └── test_*.py
├── .github/workflows/       # CI/CD pipelines
│   └── ci.yml
├── pyproject.toml           # Project configuration
├── setup.cfg                # Package configuration
├── .pre-commit-config.yaml  # Pre-commit hooks
└── README.md                # This file
```

---

## 📚 Documentation

This repository contains comprehensive planning and requirements documentation for the AutoDistiller-SLM project:

| Document | Description | Lines |
|----------|-------------|-------|
| **[ANALYSIS_REPORT.md](./ANALYSIS_REPORT.md)** | Market analysis, technical feasibility, risk assessment, financial projections | 1,018 |
| **[IMPLEMENTATION_PLAN.md](./IMPLEMENTATION_PLAN.md)** | 12-week phased execution plan with tasks, resources, budget ($282K) | 1,275 |
| **[PRD.md](./PRD.md)** | Product requirements, user stories, functional specs, API definitions | 1,126 |
| **[IDEA.md](./IDEA.md)** | Original concept and vision statement | - |

### Quick Navigation

- **Executive Summary**: See [ANALYSIS_REPORT.md §1](./ANALYSIS_REPORT.md)
- **Implementation Timeline**: See [IMPLEMENTATION_PLAN.md §2](./IMPLEMENTATION_PLAN.md)
- **User Requirements**: See [PRD.md §3](./PRD.md)
- **Technical Architecture**: See [PRD.md §6](./PRD.md)
- **Budget & Resources**: See [IMPLEMENTATION_PLAN.md §5](./IMPLEMENTATION_PLAN.md)

---

## 🚀 Key Features (Planned)

- **Document Ingestion**: Upload PDFs, text, code, or web content
- **Automated Dataset Generation**: Teacher LLM creates instruction-response pairs
- **Knowledge Distillation**: Train compact student models (0.5B-8B params)
- **Quality Validation**: Automated evaluation against benchmarks
- **Iterative Refinement**: DPO/RLHF optimization loop
- **Model Export**: GGUF, ONNX, TensorRT, vLLM formats
- **GUI-First Design**: Intuitive interface for non-ML experts
- **Local-First Architecture**: Privacy-preserving, offline-capable

---

## 📅 Project Timeline

| Phase | Duration | Milestone |
|-------|----------|-----------|
| **Phase 0** | Week 0 | Foundation & Setup |
| **Phase 1** | Weeks 1-2 | Core Data Pipeline |
| **Phase 2** | Weeks 3-4 | Training Pipeline |
| **Phase 3** | Weeks 5-6 | **MVP Complete** (end-to-end flow) |
| **Phase 4** | Weeks 7-8 | Beta Release |
| **Phase 5** | Weeks 9-10 | Production Hardening |
| **Phase 6** | Weeks 11-12 | **Production Launch** |

**Total Duration:** 12 weeks
**Team:** 2 FTE (Full-stack Engineer + ML Engineer)
**Budget:** ~$282K (including 15% contingency)

---

## 🎯 Success Criteria

### MVP (Week 6)
- ✅ End-to-end pipeline: documents → trained model
- ✅ Basic GUI for upload, training, export
- ✅ Unsloth integration for 2x speed, 50% VRAM reduction
- ✅ Quality metrics dashboard

### Production (Week 12)
- ✅ 95%+ pipeline success rate
- ✅ <2 hour average training time for 3B model
- ✅ 20-30% quality improvement over baseline
- ✅ Multi-format export (GGUF, ONNX, TensorRT)
- ✅ Comprehensive documentation and tutorials

---

## 🏗️ Technical Stack (Planned)

### Backend
- **Language:** Python 3.10+
- **ML Framework:** PyTorch 2.x + Unsloth
- **Teacher Models:** Qwen3-32B, Llama-3.1-70B (API)
- **Student Models:** Llama-3.2-1B/3B, Qwen2.5-0.5B/1.5B/3B/7B
- **Dataset:** Hugging Face Datasets
- **Evaluation:** LM Evaluation Harness, custom metrics

### Frontend
- **Framework:** React 18+ or Vue 3
- **UI Library:** Tailwind CSS + shadcn/ui
- **State:** Zustand or Pinia
- **Charts:** Recharts or Chart.js

### Infrastructure
- **Local:** Docker, SQLite
- **Cloud:** AWS S3, Lambda Labs GPUs
- **CI/CD:** GitHub Actions
- **Monitoring:** Sentry, Prometheus

---

## 📊 Market Opportunity

| Segment | Use Case | Market Size |
|---------|----------|-------------|
| ML Engineers | Domain assistants | ~500K globally |
| Startups | Cost-effective models | Growing rapidly |
| Enterprise | Private assistants | Large & underserved |
| Researchers | Distillation experiments | ~50K active |
| Edge AI Teams | Model optimization | Emerging |

**Revenue Model:** Freemium + Pro ($49/mo) + Enterprise (custom)
**Projected MRR (12 months):** $200K+

---

## 🔍 Competitive Advantages

1. **End-to-End Automation:** Only GUI solution covering full pipeline
2. **Unsloth Integration:** 2x faster training, 50% less VRAM
3. **Local-First:** Privacy-preserving, offline-capable
4. **Quality-First:** Built-in validation at every stage
5. **Multi-Format Export:** Deploy anywhere (edge, cloud, mobile)

---

## 📋 Next Steps

### Current Status (Phase 0 - Foundation)

- ✅ Repository structure initialized
- ✅ Core package scaffolding created
- ✅ CI/CD pipeline configured and active
- ✅ Pre-commit hooks set up
- ✅ Example scripts documented
- ⏳ Cloud GPU provisioning (pending)
- ⏳ Hugging Face organization setup (pending)
- ⏳ Teacher API configuration (pending)

### For Developers

1. **Get Started:**
   ```bash
   git clone https://github.com/ksjpswaroop/autodistiller-slm.git
   cd autodistiller-slm
   pip install -e ".[dev]"
   pre-commit install
   ```

2. **Run Tests:**
   ```bash
   pytest tests/ -v
   ```

3. **Try Examples:**
   ```bash
   python examples/distill_example.py --help
   ```

### For Stakeholders
1. Review [ANALYSIS_REPORT.md](./ANALYSIS_REPORT.md) for market and technical feasibility
2. Review budget and timeline in [IMPLEMENTATION_PLAN.md](./IMPLEMENTATION_PLAN.md)
3. Track progress via GitHub Issues and CI/CD status

### For Beta Testers
- Contact: [TBD]
- Beta release: Week 8
- Sign up for early access: [TBD]

---

## 🤝 Contributing

This project is currently in planning phase. Contributions welcome once development begins!

### Key Areas for Contribution
- ML pipeline optimization
- GUI/UX design
- Documentation and tutorials
- Model evaluation benchmarks
- Integration with additional teacher/student models

---

## 📄 License

MIT License - see [LICENSE](./LICENSE) (to be added)

---

## 📬 Contact

- **Project Lead:** [TBD]
- **GitHub:** [Repository URL TBD]
- **Documentation:** See docs folder (to be created)

---

## 🗂️ Repository Structure (Planned)

```
autodistiller-slm/
├── docs/                    # Documentation
│   ├── ANALYSIS_REPORT.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── PRD.md
│   └── README.md
├── src/                     # Source code
│   ├── backend/             # Python backend
│   │   ├── pipeline/        # Data & training pipeline
│   │   ├── models/          # Model wrappers
│   │   ├── evaluation/      # Quality metrics
│   │   └── api/             # REST API
│   └── frontend/            # React/Vue GUI
│       ├── components/      # UI components
│       ├── pages/           # Application pages
│       └── styles/          # CSS/Tailwind
├── tests/                   # Test suite
├── scripts/                 # Utility scripts
├── configs/                 # Configuration files
└── artifacts/               # Generated models/datasets (gitignored)
```

---

**Last Updated:** 2026-08-06
**Version:** 0.1.0 (Phase 0 - Foundation)
**Status:** Active Development
**Repository:** [github.com/ksjpswaroop/autodistiller-slm](https://github.com/ksjpswaroop/autodistiller-slm)
