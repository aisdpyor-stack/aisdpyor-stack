# Yu Zhou

I work on projects at the intersection of physics, machine learning, and scientific image analysis, with a particular interest in symmetry-aware neural networks.

> **Personal website:** [**me.zhouyu16228057.win**](https://me.zhouyu16228057.win/) ([中文](https://me.zhouyu16228057.win/zh) · [CV](https://me.zhouyu16228057.win/cv))  
> More about my background across theoretical physics and ML, notes on learning and building with AI, and a small interactive C4 symmetry toy.

## Selected research projects

### [Symmetry-Adapted Neural Networks for the Yang–Baxter Equation](https://github.com/aisdpyor-stack/ybe-symmetry-nn) *(In progress)*
M.Sc. thesis project at the University of Amsterdam exploring how symmetry-adapted bases (inspired by equivariant neural networks) can simplify neural solvers for the Yang–Baxter Equation (YBE).

**Current direction:** Decomposing group-invariant R-matrices into an invariant basis (R = Σ aᵢ Bᵢ) so an MLP predicts only the basis coefficients rather than all n² entries, reducing dimensionality compared to full-matrix baselines (arXiv:2304.07247). Planned stages: reproduce the baseline MLP, benchmark on low-dimensional SU(N)-invariant systems against known analytical solutions, and extend to higher-dimensional and quantum-group-invariant cases.

### [Equivariant Neural Networks: Symmetry, Generalization, and Group Restriction](https://github.com/aisdpyor-stack/equivariant-cnn-mnist)
A University of Amsterdam team project studying E(2)-equivariant steerable CNNs from representation-theoretic foundations to controlled benchmarks and astronomical image classification.

**My contribution:** Led the team's literature study of Weiler & Cesa (2019), authored reading notes on E(2) steerable representations, and delivered the internal seminar introducing the framework to the group; designed and executed the controlled 2×2 study comparing ordinary vs. C4-equivariant CNNs across upright and rotation-augmented regimes; analyzed symmetry-breaking on orientation-sensitive classes (`6` vs. `9`) via partial group restriction (`C4 → {e}`); contributed to conceptual discussions for the team's galaxy-morphology track and wrote the technical report. Full team breakdown in `CONTRIBUTIONS.md`.

[Code and results](https://github.com/aisdpyor-stack/equivariant-cnn-mnist) · [Team slides](https://github.com/aisdpyor-stack/equivariant-cnn-mnist/blob/master/reports/team_presentation.pdf) · [Contributions](https://github.com/aisdpyor-stack/equivariant-cnn-mnist/blob/master/CONTRIBUTIONS.md)

### [Optical-Tweezer Array Analysis and Atom Detection](https://github.com/aisdpyor-stack/optical-tweezer-atom-detection)
A project combining Mathematica analysis of optical-tweezer fluorescence arrays with neural atom-occupancy classification.

**My contribution:** Built the Mathematica analysis pipeline (background subtraction, site localization, ROI/intensity normalization, integrated-count vs. template-inner-product readout, double-Gaussian fits, and threshold/fidelity optimization), constructed labeled 7×7 patch datasets, and compared ordinary vs. C4-equivariant CNNs on clean and ambiguous regimes.

[Code and results](https://github.com/aisdpyor-stack/optical-tweezer-atom-detection) · [Contributions](https://github.com/aisdpyor-stack/optical-tweezer-atom-detection/blob/main/CONTRIBUTIONS.md)
