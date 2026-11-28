# Yu Zhou

I work on projects at the intersection of physics, machine learning, and scientific image analysis, with a particular interest in symmetry-aware neural networks.

## Selected research projects

### [Symmetry-Adapted Neural Networks for the Yang–Baxter Equation](https://github.com/aisdpyor-stack/ybe-symmetry-nn) *(In progress)*
M.Sc. thesis project at the University of Amsterdam exploring how symmetry-adapted bases (inspired by equivariant neural networks) can simplify neural solvers for the Yang–Baxter Equation (YBE).

**Current direction:** Decomposing group-invariant R-matrices into an invariant basis (R = Σ aᵢ Bᵢ) so an MLP predicts only the basis coefficients rather than all n² entries, reducing dimensionality compared to full-matrix baselines (arXiv:2304.07247). Planned stages: reproduce the baseline MLP, benchmark on low-dimensional SU(N)-invariant systems against known analytical solutions, and extend to higher-dimensional and quantum-group-invariant cases.

### [Equivariant Neural Networks: MNIST and Galaxy Classification](https://github.com/aisdpyor-stack/equivariant-cnn-mnist)
A University of Amsterdam team project combining representation-theoretic foundations, controlled handwritten-digit benchmarks, and galaxy-morphology classification.

**My contribution:** led the MNIST ordinary/C4 CNN comparisons, learning curves/checkpoints, and 6/9 group-restriction analysis; also contributed to conceptual discussions for Jane Kukler's galaxy-classification application. Jane led the galaxy experiments and Ray Tune tuning; Mark Volin developed the theoretical exposition and final interactive presentation.

[Code and results](https://github.com/aisdpyor-stack/equivariant-cnn-mnist) · [Team slides](https://github.com/aisdpyor-stack/equivariant-cnn-mnist/blob/master/reports/team_presentation.pdf) · [Contributions](https://github.com/aisdpyor-stack/equivariant-cnn-mnist/blob/master/CONTRIBUTIONS.md)

### [Optical-Tweezer Array Analysis and Atom Detection](https://github.com/aisdpyor-stack/optical-tweezer-atom-detection)
A project combining Mathematica analysis of optical-tweezer fluorescence arrays with neural atom-occupancy classification.

**My contribution:** Mathematica background correction, site localization, and ROI/intensity normalization; integrated-count vs. template-inner-product readout; double-Gaussian fits, threshold optimization, and model-fidelity estimates; labeled patch datasets and CNN/C4-equivariant comparisons.

[Code and results](https://github.com/aisdpyor-stack/optical-tweezer-atom-detection) · [Contributions](https://github.com/aisdpyor-stack/optical-tweezer-atom-detection/blob/main/CONTRIBUTIONS.md)
