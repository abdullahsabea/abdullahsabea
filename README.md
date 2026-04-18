<h1 align="center">Abdullah El Sabea</h1>
<p align="center">
  <em>Computational Mechanics · Physics-Informed Machine Learning · Additive Manufacturing</em><br/>
  Gdańsk, Poland
</p>

<p align="center">
  <a href="https://abdullahelsabea.my.canva.site/portfolio">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/abdullahsabea/GLADE_Topology_Optimisation">GLADE</a>
</p>

---

## About

I am an R&D engineer working at the intersection of **computational mechanics**, **physics-informed machine learning**, and **metal additive manufacturing**. My focus is designing intelligent systems that make structural optimisation rigorous, probabilistic, and honest about what they don't know.

Currently building **GLADE** — a Bayesian topology optimiser for functionally graded Gyroid (TPMS) lattice structures, replacing classical FEM adjoint loops with Physics-Informed Gaussian Processes and shipping every design with a per-point uncertainty field.

---

## Featured Project — GLADE

> **Generative Lattice Architecture Design Engine**  
> Mesh-free · Data-free · Uncertainty-aware · Apache-2.0

| What | How |
|---|---|
| Optimises TPMS isovalue field | Sparse variational Gaussian Process, physics residuals as loss |
| Material model | SIMP (*p* = 3), Gibson–Ashby scaling for Gyroid (*n* = 2.25) |
| Fatigue | Goodman · Soderberg · Gerber · ASME-Elliptic, evaluated simultaneously |
| Post-hoc validation | Green–Lagrange strain + 2nd Piola–Kirchhoff, classify agree/caution/diverged |
| Stack | FastAPI · PyTorch (MPS/Apple Silicon) · React + Three.js · Docker arm64 |
| Status | v0.1.0-rc1 — honest release candidate with documented gaps |

[→ View repository](https://github.com/abdullahsabea/GLADE_Topology_Optimisation) &nbsp;·&nbsp;
[→ Technical reference](https://github.com/abdullahsabea/GLADE_Topology_Optimisation/blob/main/docs/TECHNICAL_REFERENCE.md) &nbsp;·&nbsp;
[→ Science & physics doc](https://github.com/abdullahsabea/GLADE_Topology_Optimisation/blob/main/docs/SCIENCE.tex)

---

## Technical Skills

**Scientific computing**  
`PyTorch` `NumPy/SciPy` `GPyTorch` `scikit-image` `trimesh`

**Mechanics & physics**  
Topology optimisation · Nonlinear solid mechanics · TPMS lattice design · Fatigue & damage · SMA constitutive modelling · FEA (CalculiX · FEniCS)

**Software & infrastructure**  
`FastAPI` `React` `Docker` `GitHub Actions` `LaTeX` `Python` `TypeScript`

**Domains**  
Laser powder bed fusion (L-PBF) · Structural optimisation · Physics-informed ML · Bayesian inference

---

## Other Work

| Project | Description |
|---|---|
| [FatigueDesigner](https://github.com/abdullahsabea/FatigueDesigner) | Fatigue life estimation tool |
| [Thermora](https://github.com/abdullahsabea/Thermora) | Thermal analysis application |
| [mechanicalpython.github.io](https://github.com/abdullahsabea/mechanicalpython.github.io) | Python scripts for mechanical engineering (stress, thermodynamics) |

---

## Principles

- **Honest engineering** — release candidates with documented gaps, not polished facades
- **Physics first** — machine learning constrained by governing equations, not unconstrained fitting
- **Reproducibility** — every run is a ULID-keyed artifact with a deterministic replay path
- **Open science** — Apache-2.0, inspectable stack, no SaaS black boxes

---

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white"/>
</p>
