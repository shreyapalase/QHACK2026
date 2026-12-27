# Group 2 – Learning & Measurement
#### QHack 2026 | Xanadu × PennyLane

<p align="center">
<img src="https://img.shields.io/badge/QHack-2026-blueviolet" alt="QHack 2026">
<img src="https://img.shields.io/badge/Organizer-Xanadu-blue" alt="Xanadu">
<img src="https://img.shields.io/badge/Framework-PennyLane-orange" alt="PennyLane">
<img src="https://img.shields.io/badge/Language-Python-yellow" alt="Python">
<img src="https://img.shields.io/badge/Domain-Quantum%20Computing-purple" alt="Quantum Computing">
</p>

<p align="center">
  <img src="https://github.com/shreyapalase/QHACK2026/blob/main/assets/IMG-20261226-WA0002.jpeg" width="100%" >
</p>

## About Group 2 – Learning & Measurement

Learning & Measurement is the second group of the QHack 2026 quantum computing competition, organized by Xanadu.

This group focuses on exploring the relationship between quantum machine learning, quantum measurements, quantum circuit optimization, Hamiltonian simulation, and quantum optimization techniques.

The challenges explore quantum kernel methods, Pauli expectation values, quantum state reconstruction, Instantaneous Quantum Polynomial (IQP) circuits, time-dependent Hamiltonian evolution, Quantum Monte Carlo, and the Quantum Approximate Optimization Algorithm (QAOA).

This repository documents my solutions, mathematical derivations, hands-on calculations, PennyLane implementations, and experimental results for all seven challenges.

## Challenge Overview

Group 2 consists of seven challenges covering different aspects of quantum learning, measurement, simulation, and optimization.

|No. |	Challenge Name |	Description |
|---| --- |--- |
|01 |	Building a Quantum Kernel	| Construct a quantum kernel matrix using pairwise quantum kernel evaluations. |
|02	| Keep your Own Score |	Convert binary quantum measurement outcomes into Pauli expectation values.
|03	| The Scouting Report |	Reconstruct a qubit's Bloch vector and purity using expectation values.
|04	| A Relay of Phases |	Implement and optimize an Instantaneous Quantum Polynomial (IQP) circuit.
|05	| Nuclear Magnetic Resonance |	Implement unitary evolution under a time-dependent Hamiltonian.
|06	| A Basket of Options| Apply Quantum Monte Carlo to estimate the fair value of a basket option.
|07	| Approximation Ratio for QAOA |	Calculate the approximation ratio for the minimum vertex cover problem.

## Challenge Implementations

Each challenge is documented through four major components:

- Problem Statement: Understanding the original competition problem and its requirements.
- Mathematical Foundation: Exploring the theoretical concepts and mathematical principles.
- Hand Calculations: Deriving results manually with step-by-step mathematical calculations.
- Implementation & Results: Developing the solution using Python and PennyLane and analyzing the output.

### 01. Building a Quantum Kernel

**Topic**: Quantum Kernel Methods and Quantum Machine Learning

**Challenge Description**

This challenge focuses on constructing a quantum kernel matrix using quantum circuits.

Quantum kernels are used in quantum machine learning to measure the similarity between data points by mapping classical data into quantum feature spaces.


### 02. Keep your Own Score

**Topic**: Quantum Measurements and Pauli Expectation Values

**Challenge Description**

This challenge explores how quantum measurement outcomes can be used to estimate expectation values of Pauli operators.

Quantum measurements produce probabilistic outcomes, commonly represented as binary zeros and ones.

### 03. The Scouting Report

**Topic**: Bloch Sphere Representation and Quantum State Reconstruction

**Challenge Description**

This challenge focuses on reconstructing the quantum state of a single qubit using its measurement expectation values.

A single-qubit quantum state can be represented geometrically using the Bloch sphere.

### 04. A Relay of Phases

**Topic**: Instantaneous Quantum Polynomial (IQP) Circuits

**Challenge Description**

This challenge explores the implementation and optimization of Instantaneous Quantum Polynomial (IQP) circuits.

IQP circuits are a special class of quantum circuits characterized by commuting gates in a particular circuit structure.

The challenge focuses on understanding phase operations, quantum circuit construction, and the optimization of the required quantum circuit.

### 05. Nuclear Magnetic Resonance

**Topic**: Time-Dependent Hamiltonians and Unitary Evolution

**Challenge Description**

This challenge focuses on implementing quantum evolution under a time-dependent Hamiltonian.

Hamiltonians describe the energy and dynamics of quantum systems. When the Hamiltonian changes with time, the quantum state evolves according to time-dependent quantum mechanical principles.

The objective is to implement the required unitary evolution and analyze the resulting quantum state using computational simulation.

### 06. A Basket of Options

**Topic**: Quantum Monte Carlo and Financial Option Pricing

**Challenge Description**

This challenge explores the application of quantum computing techniques to financial option pricing.

It focuses on estimating the fair value of an option on a basket of financial assets using Quantum Monte Carlo methods.

The challenge connects financial mathematics, probability theory, and quantum algorithms to investigate how quantum computational methods can be applied to financial simulations.

### 07. Approximation Ratio for QAOA

**Topic**: Quantum Approximate Optimization Algorithm and Minimum Vertex Cover

**Challenge Description**

This challenge focuses on applying the Quantum Approximate Optimization Algorithm (QAOA) to a combinatorial optimization problem.

The objective is to analyze the minimum vertex cover problem using graph theory and quantum optimization techniques.

QAOA uses parameterized quantum circuits and classical optimization to search for approximate solutions to combinatorial problems.

The challenge explores the calculation of the approximation ratio to evaluate the quality of the obtained solution.


## Technologies & Tools

| Technology	 | Purpose |
| --- |--- |
| Python	 | Programming and implementation |
| PennyLane |	Quantum circuit development and simulation |
| NumPy	| Numerical computation and linear algebra |
| SciPy |	Scientific computing and optimization |
| Jupyter Notebook |	Interactive coding and hand calculations |

## Repository Structure
```text
Group-2-Learning-and-Measurement/
│
├── README.md
│
├── 01-Building-a-Quantum-Kernel/
│   ├── G2C1_BuildingAQuantumKernel.pdf
│   ├── G2S1_BuildingAQuantumKernel.ipynb
│   └──  G2C1BuildingQuantumKernel.pdf
│
├── 02-Keep-Your-Own-Score/
│   ├── G2C6_KeepYourOwnCircuitMain.pdf
│   ├── G2S2_KeepYourOwnScore.ipynb
│   └── G2C6KeepYourOwnCode.pdf
│
├── 03-The-Scouting-Report/
│   ├── G2C2_TheScoutingReport.pdf
│   ├── G2S3_ScoutingReport.ipynb
│   └──  G2C2ScoutingReport.pdf
│
├── 04-A-Relay-of-Phases/
│   ├── G2C3_ARelayOnPhases.pdf
│   ├── G2S4_ARelayofPhases.ipynb
│   └──G2C3RelayOnPhases.pdf
│
├── 05-Nuclear-Magnetic-Resonance/
│   ├── G2C4_NuclearMagneticResonance.pdf
│   ├── G2S5_ANuclearMagneticResonance.ipynb
│   └── G2C4NuclearMagneticResonance.pdf
│
└── 06-A-Basket-of-Options/
   ├── G2C5_ABasketogOptions.pdf
   ├── G2S6_ABasketofOptions.ipynb
   └──  G2C5BasketofOptions.pdf

```

## Key Learning Outcomes

Working through Group 2 provides practical exposure to:

- Quantum machine learning.
- Quantum feature maps and kernel methods.
- Quantum kernel matrix construction.
- Quantum measurement theory.
- Pauli operators and expectation values.
- Quantum state reconstruction.
- Bloch sphere representation.
- Quantum state purity.
- Instantaneous Quantum Polynomial circuits.
- Quantum circuit optimization.
- Time-dependent Hamiltonians.
- Unitary quantum evolution.
- Quantum Monte Carlo methods.
- Quantum applications in financial mathematics.
- Quantum Approximate Optimization Algorithm.
- Graph theory and combinatorial optimization.
- Minimum Vertex Cover problem.
- Approximation ratio analysis.
- Mathematical analysis of quantum circuits.
- Quantum simulation using PennyLane.

## References & Learning Resources

- QHack 2026 – Official Competition.
- Xanadu – Quantum Computing.
- PennyLane Documentation.
- PennyLane Codebook.
- PennyLane Demonstrations.
- Quantum Machine Learning Concepts.
- Quantum Measurement and Quantum Information.
- Quantum Algorithms and Optimization.
- Quantum Monte Carlo Methods.
- Quantum Approximate Optimization Algorithm.

## Acknowledgement

I would like to express my sincere gratitude to Xanadu and the PennyLane team for organizing QHack 2026 and providing an excellent opportunity to explore quantum computing through practical challenges.

Working on these challenges has been a valuable learning experience, allowing me to connect mathematical theory with quantum circuit design, quantum measurements, simulation, machine learning, and optimization.

- Author Name: Shreya Palase
- Team Name: QuantumSolo2026
- Competition: QHack 2026
- Group: Group 2 – Learning & Measurement
- Challenges Solved: 6/7

<p align="center">
<b>Designed, Developed & Documented with ❤️ Quantum Computing</b>
<br>
<i>Learning, Measuring & Exploring the Quantum World. ⚛️</i>
</p>
