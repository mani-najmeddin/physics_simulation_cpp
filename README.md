# Quantum Gravity Physics Engine

An experimental C++ physics simulation project exploring concepts from quantum mechanics, general relativity, and black-hole physics.

The project brings together six computational modules covering quantum path integrals, Hawking radiation, Einstein's field equations, geodesic motion, wavefunction evolution, and Schwarzschild black holes.

The goal is to explore important physical equations through numerical computation, mathematical modelling, and simulation.

> **Project status:** Experimental prototype. Some modules currently provide analytical calculations or simplified numerical approximations rather than complete physical simulations.

---

## Table of Contents

- [Overview](#overview)
- [Physics Modules](#physics-modules)
  - [Feynman Path Integral](#1-feynman-path-integral)
  - [Hawking Radiation](#2-hawking-radiation)
  - [Einstein Field Equations](#3-einstein-field-equations)
  - [Geodesic Equations](#4-geodesic-equations)
  - [Schrödinger Equation](#5-schrödinger-equation)
  - [Schwarzschild Black Holes](#6-schwarzschild-black-holes)
- [Technologies](#technologies)
- [Build and Run](#build-and-run)
- [Physical Constants](#physical-constants)
- [Current Limitations](#current-limitations)
- [Future Development](#future-development)

---

## Overview

The engine explores six areas of theoretical physics:

| Module | Main Concept | Computational Approach |
|---|---|---|
| Feynman Path Integral | Quantum propagator | Monte Carlo path sampling |
| Hawking Radiation | Black-hole radiation | Analytical calculations |
| Einstein Field Equations | Spacetime curvature | Metric tensor calculations |
| Geodesic Equations | Motion in curved spacetime | Numerical integration |
| Schrödinger Equation | Quantum wavefunctions | Finite-difference propagation |
| Schwarzschild Black Holes | Black-hole geometry | Analytical calculations |

The project is primarily written in C++, with an emphasis on mathematical implementation and numerical computation.

---

# Physics Modules

## 1. Feynman Path Integral

The Feynman path integral describes quantum propagation by considering contributions from possible paths between an initial and final position.

**Fundamental equation:**

\[
K(x_f,t_f;x_i,t_i)=
\int \mathcal{D}[x(t)]e^{iS[x]/\hbar}
\]

Where:

- \(K\) is the quantum propagator.
- \(S[x]\) is the action associated with a path.
- \(\hbar\) is the reduced Planck constant.

### Implementation

The module:

- Generates randomized intermediate path points.
- Calculates the action associated with each sampled path.
- Computes complex phase contributions.
- Estimates the propagator by averaging the sampled contributions.

It supports free-particle and harmonic-oscillator Lagrangians.

**Implementation:** Monte Carlo sampling.

**Current scope:** Exploratory numerical approximation using simplified path sampling and normalized units.

---

## 2. Hawking Radiation

Hawking radiation describes the theoretical thermal radiation associated with black holes.

### Fundamental equations

Hawking temperature:

\[
T_H=\frac{\hbar c^3}{8\pi GMk_B}
\]

Black-hole mass-loss rate:

\[
\frac{dM}{dt}=
-\frac{\hbar c^4}{15360\pi G^2M^2}
\]

### Implementation

The module calculates:

- Hawking temperature.
- Schwarzschild radius.
- Black-hole luminosity.
- Evaporation time.
- Bekenstein-Hawking entropy.

It also includes a numerical evaporation routine that evolves the black-hole mass over a sequence of time steps.

**Implementation:** Analytical equations with numerical time evolution.

**Current scope:** Simplified evaporation model.

---

## 3. Einstein Field Equations

Einstein's field equations describe the relationship between spacetime geometry and energy-momentum.

\[
G_{\mu\nu}+\Lambda g_{\mu\nu}
=
\frac{8\pi G}{c^4}T_{\mu\nu}
\]

The Einstein tensor is:

\[
G_{\mu\nu}
=
R_{\mu\nu}-\frac{1}{2}Rg_{\mu\nu}
\]

### Implementation

The module includes:

- A four-dimensional Minkowski metric.
- Schwarzschild metric components.
- A perfect-fluid energy-momentum tensor representation.
- A Ricci scalar estimate for the Schwarzschild vacuum case.
- The Kretschmann curvature scalar.

The Kretschmann scalar is calculated using:

\[
K=\frac{48G^2M^2}{c^4r^6}
\]

**Implementation:** Metric tensor calculations and analytical curvature expressions.

**Current scope:** Selected metric and curvature calculations, not a general numerical solver for Einstein's field equations.

---

## 4. Geodesic Equations

Geodesics describe the paths followed by freely moving particles through curved spacetime.

\[
\frac{d^2x^\mu}{d\tau^2}
+
\Gamma^\mu_{\alpha\beta}
\frac{dx^\alpha}{d\tau}
\frac{dx^\beta}{d\tau}
=0
\]

### Implementation

The module includes:

- A particle state representation.
- Schwarzschild-coordinate acceleration calculations.
- Selected Christoffel-symbol contributions.
- A numerical trajectory integration routine.
- Circular-orbit quantities.
- ISCO calculations.
- Orbital angular velocity and period.
- Specific orbital energy.

**Implementation:** Numerical integration using a simplified second-order position update.

**Current scope:** Equatorial motion in Schwarzschild spacetime.

---

## 5. Schrödinger Equation

The Schrödinger equation describes the time evolution of a non-relativistic quantum wavefunction.

\[
i\hbar\frac{\partial\psi}{\partial t}
=
\left[
-\frac{\hbar^2}{2m}\nabla^2+V(x)
\right]\psi
\]

### Implementation

The module includes:

- A one-dimensional spatial grid.
- Gaussian wavepacket initialization.
- Wavefunction normalization.
- Harmonic-oscillator potential.
- A regularized hydrogen-like potential.
- Expectation-value calculations.
- Numerical wavefunction propagation.

The propagation routine uses a finite-difference Crank–Nicolson-style approach and the Thomas algorithm for a tridiagonal system.

The simulation tracks the wavefunction norm before and after propagation.

**Implementation:** Finite-difference numerical method.

**Current scope:** One-dimensional wavefunction evolution in natural units.

---

## 6. Schwarzschild Black Holes

The Schwarzschild solution describes the spacetime geometry outside a non-rotating, uncharged spherical mass.

The metric is:

\[
ds^2=
-\left(1-\frac{r_s}{r}\right)c^2dt^2
+
\left(1-\frac{r_s}{r}\right)^{-1}dr^2
+
r^2d\Omega^2
\]

Where:

\[
r_s=\frac{2GM}{c^2}
\]

### Implementation

The module calculates:

- Schwarzschild radius.
- Innermost stable circular orbit (ISCO).
- Photon-sphere radius.
- Event-horizon area.
- Bekenstein-Hawking entropy.
- Gravitational redshift.
- Gravitational time dilation.
- Weak-field light deflection.

It also includes an effective-potential calculation for massive test particles.

**Implementation:** Analytical general-relativity equations.

---

## Technologies

### C++

- C++ standard library
- Complex number calculations
- Numerical computation
- Random number generation
- File handling

### Development Environment

The project can be built with a compatible C++ compiler, such as:

- GCC
- Clang

### Python Visualization

Python visualization is a planned companion component. Its implementation and dependencies will be documented after the plotting code has been reviewed.

---

## Build and Run

### Requirements

- GCC or Clang
- C++ compiler supporting C++11 or later

### Compile

```bash
g++ -std=c++17 -O2 -o engine quantum_gravity.cpp
```

### Run

```bash
./engine
```

The engine currently prints the calculated results to the terminal.

The Hawking evaporation routine also attempts to write a CSV file. Its output path is currently hardcoded in the source and will be made configurable in a future cleanup.

---

## Physical Constants

The engine uses the following physical constants:

| Constant | Symbol | Value |
|---|---|---|
| Reduced Planck constant | \(\hbar\) | \(1.0545718\times10^{-34}\) J·s |
| Speed of light | \(c\) | \(2.998\times10^8\) m/s |
| Gravitational constant | \(G\) | \(6.674\times10^{-11}\) N·m²/kg² |
| Boltzmann constant | \(k_B\) | \(1.380649\times10^{-23}\) J/K |
| Solar mass | \(M_\odot\) | \(1.989\times10^{30}\) kg |
| Electron mass | \(m_e\) | \(9.109\times10^{-31}\) kg |

---

## Reference Black Hole

The main black-hole calculations use a reference mass of five solar masses:

\[
M=5M_\odot
\]

| Property | Approximate Value |
|---|---:|
| Mass | \(5M_\odot\) |
| Schwarzschild radius | 14.8 km |
| Hawking temperature | \(1.23\times10^{-8}\) K |
| ISCO radius | 44.3 km |
| Photon-sphere radius | 22.2 km |

These values are theoretical results based on the Schwarzschild model.

---

## Current Limitations

This project is an educational and experimental physics implementation.

Some modules use simplified numerical methods and assumptions. In particular:

- The path-integral implementation uses simplified random path sampling.
- The Hawking evaporation routine uses a simplified time-stepping model.
- The Einstein module does not solve the complete tensor field equations.
- The geodesic integration routine is not yet a full fourth-order Runge–Kutta implementation.
- The Schrödinger solver is limited to one spatial dimension.
- The Schwarzschild calculations assume a non-rotating, uncharged black hole.

These limitations are part of the current development scope and are intended to provide clear directions for future improvements.

---

## Future Development

Potential improvements include:

- More accurate numerical integration methods.
- Improved Monte Carlo sampling for path integrals.
- Configurable simulation parameters.
- CSV export for all simulation modules.
- Python-based visualization.
- Numerical validation against analytical solutions.
- Automated tests for mathematical calculations.
- Improved modular architecture and documentation.

---

## Project Goal

The goal is to explore how mathematical models from quantum mechanics and general relativity can be translated into computational systems.

The project combines physics, mathematics, and software engineering in a single experimental codebase.
