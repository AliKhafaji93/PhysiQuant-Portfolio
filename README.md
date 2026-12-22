# PhysiQuant

**From Matter to Medicine**

Scientific computing and medical physics research workstation.

## Project overview

PhysiQuant is an independent research software project initiated by Ali Hussein Sahib Khafaji. It aims to connect numerical physics, scientific simulation, materials research and medical imaging within a modular desktop-oriented research environment.

The project is being developed for research and educational use. It is **not a validated medical device**, and it is not intended to diagnose disease, prescribe treatment or replace clinical judgement.

## Research workspaces

| Workspace | Scientific focus | Development status |
| --- | --- | --- |
| Radiation Physics & Shielding | Photon attenuation, radiation spectra, materials and numerical comparisons | Research prototype; verification ongoing |
| Material Science & Nanotechnology | Material compositions, nanocomposites and structured physical parameters | Expanding |
| Monte Carlo Simulation | Reproducible geometry, physics settings and simulation runs | Integration and validation in development |
| Medical Imaging | DICOM/CT import, visualization and research workflows | Planned / under investigation |
| Biosensors | Configurable scientific models and experimental data workflows | Planned |
| Scientific Intelligence | Source-aware research assistance and scientific Q&A | Planned / under development |

## Architecture

The development foundation includes a React/TypeScript user interface, a Python/FastAPI research service and an Electron desktop development shell.

Scientific calculation modules and simulation integrations are being separated from the interface so that methods can be tested, benchmarked and expanded independently.

```mermaid
flowchart LR
    UI["Research workspaces"] --> API["Scientific service"]
    API --> CALC["Numerical engines"]
    API --> MC["Simulation integrations"]
    API --> DATA["Research data & references"]
    API --> AI["Research assistance (planned)"]
    CALC --> QA["Validation and reproducibility"]
    MC --> QA
```

## Scientific and technical references

PhysiQuant's research direction includes established resources and tools, such as:

- [NIST XCOM](https://physics.nist.gov/PhysRefData/Xcom/html/xcom1.html) — photon cross section reference data.
- [Geant4](https://geant4.web.cern.ch/) — particle transport simulation toolkit.
- [OpenGATE](https://opengate.readthedocs.io/) — research simulation framework.
- [DICOM Standard](https://www.dicomstandard.org/) — specifications for medical imaging information.

These are independent external resources. Their inclusion does not imply endorsement, official partnership or completed integration.

## Development roadmap

- [x] Establish the modular research software foundation.
- [ ] Verify cross-platform development and production packaging.
- [ ] Expand the scientific workspace design and geometry tools.
- [ ] Benchmark simulation workflows against documented reference cases.
- [ ] Develop material and imaging data integrations with provenance.
- [ ] Evaluate AI research workflows, including source verification.
- [ ] Document limitations, uncertainty, reproducibility and data protection.

Roadmap entries are plans, not guarantees of implemented or validated capabilities.

## Responsible research

Scientific calculations require independent review of units, assumptions, uncertainty and applicable reference models. Patient data, confidential research files, credentials and unpublished results are not included in this public portfolio.

## About this repository

This repository provides a public project overview. The main PhysiQuant source repository remains private. A public source release or clinical-use claim is not implied.

**Project creator:** Ali Hussein Sahib Khafaji  
**Research interests:** Medical physics, computational physics, scientific software and materials science.

[Developer profile](https://github.com/AliKhafaji93)
