# NTAgent-Demo

Interactive online showcase for **NTAgent v2.3.0** — a general-purpose LC-HRMS non-target analysis (NTA) identification & molecular-networking workbench.

**Live Demo:** [https://z704898182.github.io/NTAgent-Demo/](https://z704898182.github.io/NTAgent-Demo/)

<img src="ntagent_demo_qr.svg" alt="Scan to open NTAgent-Demo" width="180" />

## Highlights

- **General Surfactant & Transformation Product Cohort (16 features, ESI−)**:
  - **Cluster 1 (6 nodes)**: Alkylbenzenesulfonates (`C1`–`C3-ABS`) → oxidized/sulfated TPs (`p-Cresol sulfate`, `OH-C2-ABS`) + `2-ANS` (`+CH₂`, `+O` ML bridges)
  - **Cluster 2 (5 nodes)**: Carboxylated / dicarboxylated PEGs (`cPEG-EO5/6` → `dcPEG-EO5/6`) via `+O−H₂` ML oxidation bridge + L5 analog `m/z 373`
  - **Cluster 3 (4 nodes)**: Octylphenol ethoxylate sulfates (`OPEOS-EO2/3/5`, `+EO` / `+2EO`) + hexadecyl sulfate (`C16-AS`)
  - **Isolate (1 node)**: Level 4 unknown formula (`C₁₁H₁₀O₃S`)
- **Multi-Engine Consensus Stack**: MassBank library matching, `GLACIER`, `FIORA v1.0`, `MIST v2`, `Analog RAG`, `Ranker v2.1`, and `FBMN` (`Modified Cosine` + `Spectral Entropy` + `MS2DeepScore v2`).
- **Live Physics Molecular Network**: 60fps spring-charge force-directed layout with real-time desktop/touch node dragging and dual experimental MS² mirror inspection.
- **Zero-Dependency Static Bundle**: Self-contained offline HTML (`0` external CDN calls), desktop & mobile responsive, sanitized for public demonstration.
