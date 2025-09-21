### Project Name
Blacktorch — Compute-Driven Heatshield Mass Reduction

### Purpose
Deliver a reproducible program that uses high-fidelity physics simulation, materials informatics, and optimization to achieve a 10X reduction in heatshield mass for space launch vehicles while meeting thermal protection, structural, and manufacturing constraints.

### Core hypothesis
A combination of physics-first modeling, massively-parallel simulation, data-driven surrogate models, and multi-objective optimization will find radically lighter heatshield designs faster than human trial-and-error. Optimized geometry, graded materials, and advanced manufacturing constraints will enable up to tenfold mass savings without compromising mission safety.

---

### Technical approach
- Physics first
  - Start from conservation laws for heat transfer and mechanics. Use transient conduction, ablation and radiation models, and coupled thermo-structural response to derive required thermal capacity and peak temperature tolerances for a given mission heat flux profile.
- Hierarchical modeling
  - Use high-fidelity CFD and conjugate heat transfer for local heating, 3D transient finite element analysis for thermomechanics, and reduced-order models to propagate mission-level effects quickly.
- Data-driven surrogates
  - Train surrogate models with simulation data to predict peak temperature, mass fraction ablated, and structural margin orders of magnitude faster than full solves.
- Optimization loop
  - Multi-objective optimization across mass, peak temperature, ablation, manufacturability, and cost using Bayesian optimization, gradient-based topology optimization, and constrained genetic methods.
- Materials and architecture co-design
  - Co-optimize graded composites, cellular and lattice core structures, surface coatings, and sacrificial layers with constraints from manufacturability and testing.
- Manufacturing-aware constraints
  - Include additive manufacturing limits, inspection and joining requirements, and real-world tolerances in the optimization constraints.
- Verification and validation
  - Progressive V&V pipeline: unit physics checks, cross-verification between solvers, hardware-in-the-loop small-scale tests, and flight-qualification test plans.

---

### Success criteria
- Demonstrable candidate designs with mass reduced by a factor of 10 relative to baseline heatshield mass for the same mission heat flux profile.
- Verified thermal protection performance predicting peak surface and substrate temperatures below allowable limits.
- Manufacturability within current or near-term additive manufacturing capabilities.
- Traceable uncertainty quantification showing margin under model and material uncertainty.

---

### Repo structure
- docs Design rationale and process guides
- sim High-fidelity solver integrations and wrappers
- rop Reduced-order models and surrogate model training
- opt Optimization pipelines and objective definitions
- materials Materials database and parametrizations
- vvt Verification, validation, and test cases
- examples End-to-end example integrating sim, rop, and opt for a reference mission
- tools Utilities for data handling, parallel execution, and experiment tracking

---

### Quick start
1. Clone repo and install requirements as documented in docs/setup.md.
2. Run example reference mission pipeline to produce baseline and candidate designs using the example script in examples/run_reference.sh.
3. Inspect outputs in examples/results including temperature histories, mass breakdown, and optimization history.

---

### Metrics and evaluation
- **Mass reduction** measured as baseline mass divided by candidate mass.
- **Thermal margin** as maximum predicted substrate temperature versus allowable temperature.
- **Ablation loss** as predicted mass lost during peak heating.
- **Manufacturability score** combining feature size, overhangs, and build time.
- **Uncertainty coverage** as probability that all constraints are met given input uncertainties.

---

### Risks and mitigations
- Risk: Model mismatch with real ablation physics. Mitigation: conservative safety factors and early small-scale tests.
- Risk: Surrogates extrapolate poorly. Mitigation: active learning and exploration sampling at uncertainty hotspots.
- Risk: Manufacturability constraints mis-specified. Mitigation: early collaboration with manufacturing partners and iterative constraint tightening.

---

### Roadmap
- Phase 0 Data and baseline characterization
- Phase 1 High-fidelity simulation ensemble and surrogate building
- Phase 2 Optimization and topology driven design discovery
- Phase 3 Manufacture constraints and small-scale validation
- Phase 4 Full-scale testing and flight demonstration planning

---

### Contributors
- Systems engineers, simulation scientists, materials scientists, optimization experts, test engineers.

### License
Open source license as specified in LICENSE file.
