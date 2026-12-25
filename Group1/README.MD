# Group 1 – Algorithms & Simulation
#### QHack 2026 | Xanadu × PennyLane

<p align="center">
<img src="https://img.shields.io/badge/QHack-2026-blueviolet" alt="QHack 2026">
<img src="https://img.shields.io/badge/Organizer-Xanadu-blue" alt="Xanadu">
<img src="https://img.shields.io/badge/Framework-PennyLane-orange" alt="PennyLane">
<img src="https://img.shields.io/badge/Language-Python-yellow" alt="Python">
<img src="https://img.shields.io/badge/Domain-Quantum%20Computing-purple" alt="Quantum Computing">
</p>

### About Group 1 – Algorithms & Simulation

Algorithms & Simulation is the first group of the QHack 2026 quantum computing competition, organized by Xanadu.

This group focuses on implementing and understanding fundamental and advanced quantum algorithms through mathematical reasoning, quantum circuit design, and computational simulation using PennyLane.

The challenges explore quantum state verification, Fourier transforms, fermionic systems, quantum phase estimation, hidden subgroup problems, quantum differential equations, and Grover's search algorithm.

This repository documents my solutions, mathematical derivations, hands-on calculations, PennyLane implementations, and experimental results for all seven challenges.

### Challenge Overview

Group 1 consists of seven challenges covering different aspects of quantum algorithms and simulation.

|No.  |	Challenge Name|	Description |
|---|---|---|
|01	| Goal or No Goal? |	Certify a GHZ quantum state using measurements beyond a simple computational-basis histogram. |
|02 |	Playing Period	| Implement the Quantum Fourier Transform (QFT) from scratch using quantum gates and controlled operations.|
|03 | Fermionic VQE	| Apply the Variational Quantum Eigensolver (VQE) to estimate the ground-state energy of a fermionic Hamiltonian.|
|04	| The Draft Lottery |	Use Quantum Phase Estimation (QPE) to extract the complete eigenvalue spectrum of a quantum system, including low-probability eigenstates. |
|05	| The Hidden Subgroup Stage |	Determine whether a given dataset satisfies a specified symmetry associated with a hidden subgroup. |
|06	| Diffuse and Conquer |	Solve a diffusion differential equation using Quantum Singular Value Transformation (QSVT).|
|07 |	Grover's Little Helper |	Implement Grover's search algorithm using an auxiliary qubit to perform the search in a single shot.|

### Challenge Implementations

Each challenge is documented through four major components:

- **Problem Statement**: Understanding the original competition problem and its requirements.
- **Mathematical Foundation**: Exploring the theoretical concepts and mathematical principles.
- **Hand Calculations** : Deriving results manually with step-by-step mathematical calculations.
- **Implementation & Results** : Developing the solution using Python and PennyLane and analyzing the output.

## 01. Goal or No Goal?

<text>**Topic** : GHZ State Verification</text>

**Challenge Description**

The challenge focuses on verifying whether a quantum system is prepared in a Greenberger–Horne–Zeilinger (GHZ) state.

It explores how quantum correlations and measurements can be used to distinguish a genuine GHZ state from other quantum states that may produce similar computational-basis measurement statistics.

### Mathematical Foundation
- GHZ state preparation.
- Quantum superposition and entanglement.
- Pauli operators and measurement bases.
- Quantum correlations and expectation values.
- Hand Calculations
- GHZ state construction.
- Quantum state representation.
- Measurement probability calculations.
- Correlation and expectation value calculations.

#### Files -

- [View Problem Statement](./G1C1GoalOrNotGoal.pdf)
- [View Implememtation](./GoalOrNoGoal.ipynb)
- [view Hands-on Calculation](./G1C1GoalOrNoGoal.pdf)


## 02. Playing Period

<text>**Topic**: Quantum Fourier Transform (QFT)</text>

**Challenge Description**

The challenge involves implementing the Quantum Fourier Transform from scratch using fundamental quantum gates.

The QFT transforms quantum states into the Fourier basis and is an important building block of quantum algorithms such as quantum phase estimation.

### Mathematical Foundation
- Discrete Fourier Transform.
- Quantum Fourier Transform.
- Hadamard gates.
- Controlled phase-rotation gates.
- Quantum circuit decomposition.
- Hand Calculations
- QFT mathematical formulation.
- Transformation of computational basis states.
- Phase rotation calculations.
- Step-by-step quantum state evolution.

#### Files -

- [View Problem Statement](./G1C2_PlayingPeriod.pdf)
- [View Implememtation](./G1S2_PlayingPeriod.ipynb)
- [view Hands-on Calculation](./G1C2PlayingPeriod.pdf)


## 03. Fermionic VQE

<text>**Topic** : Variational Quantum Eigensolver for Fermionic Systems</text>

**Challenge Description**

This challenge explores the application of the Variational Quantum Eigensolver (VQE) to fermionic quantum systems.

The objective is to estimate the ground-state energy of a fermionic Hamiltonian through a hybrid quantum-classical optimization process.

#### Mathematical Foundation
- Fermionic creation and annihilation operators.
- Canonical anticommutation relations.
- Jordan–Wigner transformation.
- Hamiltonian representation.
- Variational Quantum Eigensolver.
- Classical optimization.
- Hand Calculations
- Fermionic operator algebra.
- Fermionic-to-qubit mapping.
- Hamiltonian construction.
- Expectation value calculations.
- Ground-state energy estimation.

#### Files -

- [View Problem Statement](./G1C1_GoalOrNotGoal.pdf)
- [View Implememtation](./GoalOrNoGoal.ipynb)
- [view Hands-on Calculation](./G1C1GoalOrNoGoal.pdf)

## 04. The Draft Lottery

<text>**Topic** : Quantum Phase Estimation (QPE)</text>

**Challenge Description**

This challenge focuses on extracting the eigenvalue spectrum of a quantum system using Quantum Phase Estimation.

It explores how quantum phase information can be encoded, processed, and measured to identify the eigenphases associated with a unitary operator, including eigenstates with small initial overlap.

### Mathematical Foundation
- Eigenvalues and eigenvectors.
- Unitary operators.
- Quantum Phase Estimation.
- Controlled unitary operations.
- Inverse Quantum Fourier Transform.
- Quantum measurement probabilities.
- Hand Calculations
- Eigenvalue and eigenphase relationships.
- Unitary operator analysis.
- Controlled-unitary transformations.
- Phase register calculations.
- Measurement probability analysis.

#### Files -

- [View Problem Statement](./G1C1_GoalOrNotGoal.pdf)
- [View Implememtation](./GoalOrNoGoal.ipynb)
- [view Hands-on Calculation](./G1C1GoalOrNoGoal.pdf)

## 05. The Hidden Subgroup Stage

<text>**Topic** : Hidden Subgroup Problem and Symmetry Detection</text>

**Challenge Description**

This challenge investigates the relationship between mathematical symmetry and quantum computational methods.

The objective is to determine whether a given dataset satisfies a specified symmetry associated with a hidden subgroup.

### Mathematical Foundation
- Group theory.
- Subgroups and group operations.
- Symmetry properties.
- Hidden Subgroup Problem.
- Quantum state representations.
- Hand Calculations
- Group and subgroup identification.
- Mathematical symmetry conditions.
- Dataset transformation analysis.
- Verification of subgroup-related properties.

#### Files -

- [View Problem Statement](./G1C1_GoalOrNotGoal.pdf)
- [View Implememtation](./GoalOrNoGoal.ipynb)
- [view Hands-on Calculation](./G1C1GoalOrNoGoal.pdf)

## 06. Diffuse and Conquer

<text>**Topic**: Quantum Singular Value Transformation (QSVT)</text>

**Challenge Description**

This challenge explores solving a diffusion differential equation using quantum computational techniques.

It uses Quantum Singular Value Transformation (QSVT) to process an encoded operator and approximate the required mathematical transformation associated with the diffusion problem.

### Mathematical Foundation
- Diffusion differential equations.
- Linear algebra and matrix representations.
- Singular Value Decomposition.
- Quantum Singular Value Transformation.
- Polynomial transformations.
- Quantum circuit implementation.
- Hand Calculations
- Diffusion equation formulation.
- Matrix representation of the system.
- Singular value calculations.
- Polynomial approximation.
- Transformation and numerical analysis.

#### Files -

- [View Problem Statement](./G1C1_GoalOrNotGoal.pdf)
- [View Implememtation](./GoalOrNoGoal.ipynb)
- [view Hands-on Calculation](./G1C1GoalOrNoGoal.pdf)

## 07. Grover's Little Helper

<text>**Topic** : Grover's Search Algorithm with an Auxiliary Qubit</text>

**Challenge Description**

This challenge focuses on implementing Grover's quantum search algorithm using an auxiliary qubit.

It explores how quantum interference and amplitude amplification can be used to identify a target state, with the challenge specifically requiring a single-shot search implementation.

### Mathematical Foundation
- Quantum superposition.
- Grover oracle.
- Auxiliary qubit.
- Phase kickback.
- Amplitude amplification.
- Diffusion operator.
- Quantum measurement.
- Hand Calculations
- Initial uniform superposition.
- Auxiliary qubit preparation.
- Oracle transformation.
- Phase kickback.
- Diffusion operator. 
- Final target-state probability.

#### Files -

- [View Problem Statement](./G1C1_GoalOrNotGoal.pdf)
- [View Implememtation](./GoalOrNoGoal.ipynb)
- [view Hands-on Calculation](./G1C1GoalOrNoGoal.pdf)

## Technologies & Tools

| Technology        | Purpose                                      |
|-------------------|----------------------------------------------|
| Python            | Programming and implementation               |
| PennyLane         | Quantum circuit development and simulation   |
| NumPy             | Numerical computation and linear algebra     |
| SciPy             | Scientific computing and optimization        |
| Jupyter Notebook  | Interactive coding and hand calculations     |

### Repository Structure
```text

Group-1-Algorithms-and-Simulation/
│
├── README.md
│
├── 01-Goal-or-No-Goal/
│   ├── Problem-Statement.md
│   ├── Implementation.ipynb
│   ├── Calculations.md
│   └── Results/
│
├── 02-Playing-Period/
│   ├── Problem-Statement.md
│   ├── Implementation.ipynb
│   ├── Calculations.md
│   └── Results/
│
├── 03-Fermionic-VQE/
│   ├── Problem-Statement.md
│   ├── Implementation.ipynb
│   ├── Calculations.md
│   └── Results/
│
├── 04-The-Draft-Lottery/
│   ├── Problem-Statement.md
│   ├── Implementation.ipynb
│   ├── Calculations.md
│   └── Results/
│
├── 05-The-Hidden-Subgroup-Stage/
│   ├── Problem-Statement.md
│   ├── Implementation.ipynb
│   ├── Calculations.md
│   └── Results/
│
├── 06-Diffuse-and-Conquer/
│   ├── Problem-Statement.md
│   ├── Implementation.ipynb
│   ├── Calculations.md
│   └── Results/
│
└── 07-Grovers-Little-Helper/
    ├── Problem-Statement.md
    ├── Implementation.ipynb
    ├── Calculations.md
    └── Results/
```
## Key Learning Outcomes

Working through Group 1 provides practical exposure to:

- Quantum state preparation and verification.
- Entanglement and multi-qubit correlations.
- Quantum Fourier Transform.
- Fermionic quantum computation.
- Variational Quantum Eigensolver.
- Quantum Phase Estimation.
- Group theory and hidden subgroup problems.
- Quantum differential equation solving.
- Quantum Singular Value Transformation.
- Grover's quantum search algorithm.
- Mathematical analysis of quantum circuits.
 
### References & Learning Resources
- QHack – Official Competition
- Xanadu – Quantum Computing
- PennyLane Documentation
- PennyLane Codebook
- PennyLane Demonstrations
- Quantum Computing Concepts

## Acknowledgement

I would like to express my sincere gratitude to Xanadu and the PennyLane team for organizing QHack 2026 and providing an excellent opportunity to explore quantum computing through practical challenges.

Working on these challenges has been a valuable learning experience, allowing me to connect mathematical theory with quantum circuit design, simulation, and hands-on implementation.

- **Author Name**: Shreya Palase

- **Team Name**: QuantumSolo2026

- **Competition**: QHack 2026

- **Group**: Group 1 – Algorithms & Simulation

- **Challenges Solved**: 7/7

<p align="center">
<b>Designed, Developed & Documented with ❤️ Quantum Computing</b>
<br>
<i>Exploring the Quantum World, One Algorithm at a Time. ⚛️</i>
</p>
