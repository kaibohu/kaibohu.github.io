---
layout: page
permalink: /research/
title: Research
description: 
nav: true
nav_order: 2
---

<style>
  .research-quote { margin: 0 0 1.75rem; padding: 0 0 0 1rem; border-left: 2px solid var(--global-divider-color); font-size: 0.9375rem; }
  .research-quote p { margin-bottom: 0.5rem; font-style: italic; }
  .research-quote-source { font-size: 0.875rem; color: var(--global-text-color-light); }
  .research-topics { margin-top: 1.5rem; }
  .research-topics details { border-bottom: 1px solid var(--global-divider-color); }
  .research-topics details:first-child { border-top: 1px solid var(--global-divider-color); }
  .research-topics summary {
    display: grid;
    grid-template-columns: 1.5rem minmax(0, 1fr) 1rem;
    gap: 0.75rem;
    align-items: start;
    padding: 1rem 0;
    cursor: pointer;
    list-style: none;
  }
  .research-topics summary::-webkit-details-marker { display: none; }
  .research-topics summary::marker { content: ""; }
  .research-topics summary:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: 4px;
  }
  .research-topic-number, .research-topic-title { font-size: 1.15rem; font-weight: 500; line-height: 1.4; }
  .research-topic-number { color: var(--global-theme-color); }
  .research-topic-title, .research-topic-subtitle { display: block; }
  .research-topic-subtitle { margin-top: 0.25rem; font-size: 0.95rem; line-height: 1.5; color: var(--global-text-color-light); }
  .research-topics summary:hover .research-topic-title { color: var(--global-theme-color); }
  .research-topics summary > i { margin-top: 0.4rem; font-size: 0.8rem; color: var(--global-theme-color); }
  .research-topics details[open] summary > i { transform: rotate(180deg); }
  .research-topic-content { margin: 0.25rem 0 1.25rem 2.25rem; overflow-wrap: anywhere; }
  .research-topic-content ul { padding-left: 1.25rem; }
  .research-topic-content li { margin-bottom: 0.5rem; }
  @media (max-width: 575px) {
    .research-topics summary { gap: 0.5rem; }
    .research-topic-content { margin-left: 0; }
  }
  @media print {
    .research-topics details::details-content { content-visibility: visible; }
    .research-topics details > .research-topic-content { display: block; }
    .research-topics summary > i { display: none; }
  }
</style>

<blockquote class="research-quote" cite="https://doi.org/10.1070/RM1998v053n01ABEH000005">
  <p>“Mathematics is a part of physics. Physics is an experimental science, a part of natural science. Mathematics is the part of physics where experiments are cheap.”</p>
  <div class="research-quote-source">V. I. Arnold, <cite><a href="https://doi.org/10.1070/RM1998v053n01ABEH000005">On teaching mathematics</a></cite> (1998), p. 229.</div>
</blockquote>

My research connects numerical analysis with geometry, topology, and mathematical physics. I am interested in the passage between continuous and discrete structures: how to represent geometric objects, preserve physical laws, and understand the analytical and physical consequences of discretization. Finite Element Exterior Calculus (FEEC) and Finite Element Tensor Calculus (FETC) provide a common starting point for several closely connected directions.

<div class="research-topics">
<details id="finite-element-tensor-calculus">
<summary>
  <span class="research-topic-number">1.</span>
  <span><span class="research-topic-title">Finite Element Tensor Calculus</span><span class="research-topic-subtitle">Tensor symmetries, differential geometry, representation theory, and a general finite element periodic table.</span></span>
  <i class="fas fa-chevron-down" aria-hidden="true"></i>
</summary>
<div class="research-topic-content" markdown="1">

I am developing a framework of FETC for discretizing tensor fields and geometric structures, including stresses, metrics, connections, and curvature. Representation theory and Bernstein–Gelfand–Gelfand (BGG) constructions describe their algebraic symmetries and organize the differential operators and compatibility conditions connecting them. A central aim is a general finite element periodic table extending beyond differential forms to tensors with different symmetries. Our [construction of finite element form-valued forms](https://arxiv.org/abs/2503.03243) provides one step in this direction. I am interested in both the algebraic organization and its analytical foundations: natural degrees of freedom, traces, commuting projections, stability, and convergence, including conforming, spline, and distributional realizations.

Some references:

- [Complexes from complexes](https://doi.org/10.1007/s10208-021-09498-9) (with Douglas N. Arnold).
- [BGG sequences with weak regularity and applications](https://doi.org/10.1007/s10208-023-09608-9) (with Andreas Čap).
- [Finite element form-valued forms: Construction](https://arxiv.org/abs/2503.03243) (with Ting Lin).
- [A 2-complex containing Sobolev spaces of matrix fields](https://arxiv.org/abs/2507.11869) (with Jay Gopalakrishnan and Joachim Schöberl).
- [Generalized finite element systems for smooth differential forms and Stokes’ problem](https://doi.org/10.1007/s00211-018-0970-6) (with Snorre H. Christiansen).
- [Towards Finite Element Tensor Calculus (FETC)](https://kaibohu.github.io/homepage/2026FoCM.pdf), FoCM 2026, slides.

</div>
</details>

<details id="topological-hydrodynamics">
<summary>
  <span class="research-topic-number">2.</span>
  <span><span class="research-topic-title">Computational Topological Hydrodynamics and MHD</span><span class="research-topic-subtitle">Topology, conservation laws, self-organization, and reliable long-time computation.</span></span>
  <i class="fas fa-chevron-down" aria-hidden="true"></i>
</summary>
<div class="research-topic-content" markdown="1">

Fusion and astrophysics provide important physical motivations for this work. I study how geometric and topological structures influence the evolution of fluids and magnetic fields, and how numerical methods can reproduce these mechanisms. Problems of interest include magnetic relaxation, turbulence, dynamo action, and the transport and diffusion of differential forms. My earlier work focused on how to preserve constraints and invariants. In particular, our [helicity-conservative discretization of incompressible MHD](https://doi.org/10.1016/j.jcp.2021.110284) preserves magnetic and cross helicity, together with the magnetic divergence constraint and the discrete energy law.

Increasingly, I ask why their preservation matters, which structures determine the long-time behavior, and where conservation alone is insufficient. Our [work on magnetic relaxation](https://doi.org/10.1137/25M1727540) demonstrates how helicity constrains the dynamics through magnetic topology, and how preserving this constraint can make a striking difference to numerical evolution. Our subsequent [work on local and global helicity preservation](https://arxiv.org/abs/2603.12134) examines both the effectiveness and the limitations of helicity as a constraint on magnetic topology.

For dynamo problems, our [work on spectra and pseudospectra](https://arxiv.org/abs/2610.01501) goes beyond eigenvalues to study transient growth and sensitivity in non-normal evolution. This connects with our [work on long-time asymptotics](https://arxiv.org/abs/2611.21169), where V. I. Arnold’s generalized Hodge theory and, for potential flows, weighted Hodge theory and Witten transforms link topology to stationary states and asymptotic dynamics. A central aim is to preserve these mechanisms discretely, including antidynamo results that exclude spurious numerical growth.

Some references:

- [Stable finite element methods preserving ∇·B = 0 exactly for MHD models](https://doi.org/10.1007/s00211-016-0803-4) (with Yicong Ma and Jinchao Xu).
- [Helicity-conservative finite element discretization for incompressible MHD systems](https://doi.org/10.1016/j.jcp.2021.110284) (with Young-Ju Lee and Jinchao Xu).
- [Helicity-preserving finite element discretization for magnetic relaxation](https://doi.org/10.1137/25M1727540) (with Boris D. Andrews, Patrick E. Farrell, and Mingdong He).
- [Global and local helicity-preservation in the finite element discretization of magnetic relaxation](https://arxiv.org/abs/2603.12134) (with Patrick E. Farrell, Mingdong He, and Ganghui Zhang).
- [Finite element exterior calculus for spectra and pseudospectra of advection-diffusion of differential forms](https://arxiv.org/abs/2610.01501) (with Daniele Boffi, Yizhou Liang, and Umberto Zerbinati).
- [Long-time asymptotics of advection-diffusion of finite element differential forms](https://arxiv.org/abs/2611.21169) (with Jindong Wang and Umberto Zerbinati).
- [Structure-preserving finite element method for the 2D MHD-α turbulence system](https://arxiv.org/abs/2611.34410) (with Patrick E. Farrell and Mingdong He).
- [Towards Computational Topological (Magneto)Hydrodynamics](https://kaibohu.github.io/homepage/2026FoCM-PDE.pdf), FoCM 2026, slides.

</div>
</details>

<details id="continuum-mechanics">
<summary>
  <span class="research-topic-number">3.</span>
  <span><span class="research-topic-title">Continuum Mechanics and Robust Computation</span><span class="research-topic-subtitle">Geometric formulations, compatible discretizations, and solvers that remain reliable in limiting regimes.</span></span>
  <i class="fas fa-chevron-down" aria-hidden="true"></i>
</summary>
<div class="research-topic-content" markdown="1">

I am interested in the algebraic and geometric structures underlying elasticity, generalized continua, and coupled physical systems. Differential complexes help relate kinematics, stresses, microstructure, and compatibility, and suggest mixed formulations with built-in stability. A recurring question is whether discretization respects the relations between models as material parameters or geometric scales change. This connects the construction of tensor finite elements with locking, incompressible and thin-structure limits, and robust preconditioning. Differential complexes and the BGG machinery provide a unified perspective.

Some references:

- [Nonlinear elasticity complex and a finite element diagram chase](https://doi.org/10.1007/978-981-97-6508-9_11).
- [BGG sequences with weak regularity and applications](https://doi.org/10.1007/s10208-023-09608-9) (with Andreas Čap).
- [Intrinsic mixed finite element methods for linear Cosserat elasticity](https://doi.org/10.1137/24M1706578) (with Andrea Dziubek, Michael Karow, and Michael Neunteufel).
- [Modelling generalized continua via homological algebra](https://kaibohu.github.io/homepage/2026Prague-modelling.pdf), Prague 2026, slides.

</div>
</details>

<details id="numerical-relativity">
<summary>
  <span class="research-topic-number">4.</span>
  <span><span class="research-topic-title">Numerical Relativity</span><span class="research-topic-subtitle">Compatible formulations and discretizations of gravitational field equations.</span></span>
  <i class="fas fa-chevron-down" aria-hidden="true"></i>
</summary>
<div class="research-topic-content" markdown="1">

Einstein’s equations combine evolution with geometric constraints, gauge freedom, and tensor symmetries. I am interested in formulations that make these structures explicit and allow their discrete counterparts to be built into numerical methods. Our work on the linearized ADM equations uses a Hodge–Dirac wave formulation based on the divdiv complex to connect well-posedness, constraint propagation, and compatible approximation. Conformal complexes and finite elements for symmetric, trace-free tensors provide another connection with gravitational fields. A longer-term direction is to extend these ideas to nonlinear geometry and Einstein’s equations, with particular attention to the interaction between gauge choices, constraints, stability, and long-time evolution.

Some references:

- [Hodge-Dirac wave systems and structure-preserving discretizations of the linearized Einstein equations](https://arxiv.org/abs/2511.19441) (with Marien-Lorenzo Hanot).
- [Finite elements for symmetric and traceless tensors in three dimensions](https://arxiv.org/abs/2311.16077) (with Ting Lin and Bowen Shi).
- [Some Hilbert complexes in general relativity](https://kaibohu.github.io/homepage/2020ICERM.pdf), ICERM 2020, slides.

</div>
</details>

<details id="discrete-differential-geometry">
<summary>
  <span class="research-topic-number">5.</span>
  <span><span class="research-topic-title">Discrete Differential Geometry</span><span class="research-topic-subtitle">Discrete metrics, connections, curvature, and geometric PDEs from an FETC perspective.</span></span>
  <i class="fas fa-chevron-down" aria-hidden="true"></i>
</summary>
<div class="research-topic-content" markdown="1">

I approach discrete differential geometry through the representation of geometric objects as finite element fields and distributions. Regge metrics and the [extended Regge complex](https://arxiv.org/abs/2312.11709) connect this viewpoint with discrete curvature, torsion, and linearized Riemann–Cartan geometry. I am interested in how geometric identities, compatibility, and cohomology survive discretization, and in developing higher-order constructions and approximation theory. A complementary direction concerns numerical methods for nonlinear geometric PDEs, including isometric embedding and geometric evolution. These problems contribute to a numerical analysis and PDE perspective on discrete differential geometry.

Some references:

- [Finite element systems for vector bundles: elasticity and curvature](https://doi.org/10.1007/s10208-022-09555-x) (with Snorre H. Christiansen).
- [Extended Regge complex for linearized Riemann-Cartan geometry and cohomology](https://arxiv.org/abs/2312.11709) (with Snorre H. Christiansen and Ting Lin).
- [Finite element methods for isometric embedding of Riemannian manifolds](https://arxiv.org/abs/2602.18722) (with Guangwei Gao, Buyang Li, and Ganghui Zhang).

</div>
</details>

<details id="general-discrete-structures">
<summary>
  <span class="research-topic-number">6.</span>
  <span><span class="research-topic-title">Geometry and Physics on General Discrete Structures</span><span class="research-topic-subtitle">Continuous and discrete descriptions of geometry, topology, and physical systems.</span></span>
  <i class="fas fa-chevron-down" aria-hidden="true"></i>
</summary>
<div class="research-topic-content" markdown="1">

More broadly, I am interested in geometric and physical theories on discrete structures, including meshes, cell complexes, networks, and lattices. The questions go in both directions: which continuous structures can be represented discretely, and which discrete constructions admit meaningful continuum interpretations? Incidence relations and cohomology provide a topological starting point, but metric information, tensor symmetries, constitutive laws, and dynamics are equally important.

Some references:

- [Many facets of cohomology: differential complexes and structure-aware formulation](https://doi.org/10.1098/rsos.250728).
- [An exterior calculus framework for polytopal methods](https://doi.org/10.4171/JEMS/1602) (with Francesco Bonaldi, Daniele A. Di Pietro, and Jérôme Droniou).
- [Convergence and stability of discrete exterior calculus for the Hodge Laplace problem in two dimensions](https://arxiv.org/abs/2505.08966) (with Snorre H. Christiansen, Anil N. Hirani, and Chengbin Zhu).
- [ReLUᵏ neural de Rham complexes](https://arxiv.org/abs/2607.22478) (with Jindong Wang and Jinchao Xu).

</div>
</details>
</div>
