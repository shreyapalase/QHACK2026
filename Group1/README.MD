# Group 1 – Algorithms & Simulation
#### QHack 2026 | Xanadu × PennyLane

<p align="center">
<img src="https://img.shields.io/badge/QHack-2026-blueviolet" alt="QHack 2026">
<img src="https://img.shields.io/badge/Organizer-Xanadu-blue" alt="Xanadu">
<img src="https://img.shields.io/badge/Framework-PennyLane-orange" alt="PennyLane">
<img src="https://img.shields.io/badge/Language-Python-yellow" alt="Python">
<img src="https://img.shields.io/badge/Domain-Quantum%20Computing-purple" alt="Quantum Computing">
</p>

<div style="background:#071329; color:white; padding:60px 20px; text-align:center; border-radius:15px;">

<h3 style="color:#52d5ff; letter-spacing:5px;">QHACK 2026</h3>

<h1 style="font-size:55px; color:white;">
BEYOND THE<br>ALGORITHM
</h1>

<h2 style="color:#52d5ff;">ALGORITHM & SIMULATION</h2>

<p>SIMULATE • COMPUTE • INNOVATE</p>

<h2 style="background:#245bff; padding:15px; display:inline-block; border-radius:8px;">
GROUP 01
</h2>

<p>THINK SMARTER. COMPUTE FASTER.</p>

</div>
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


## 02. Playing Period

<text>**Topic**: Quantum Fourier Transform (QFT)</text>

**Challenge Description**

The challenge involves implementing the Quantum Fourier Transform from scratch using fundamental quantum gates.

The QFT transforms quantum states into the Fourier basis and is an important building block of quantum algorithms such as quantum phase estimation.

## 03. Fermionic VQE

<text>**Topic** : Variational Quantum Eigensolver for Fermionic Systems</text>

**Challenge Description**

This challenge explores the application of the Variational Quantum Eigensolver (VQE) to fermionic quantum systems.

The objective is to estimate the ground-state energy of a fermionic Hamiltonian through a hybrid quantum-classical optimization process.

## 04. The Draft Lottery

<text>**Topic** : Quantum Phase Estimation (QPE)</text>

**Challenge Description**

This challenge focuses on extracting the eigenvalue spectrum of a quantum system using Quantum Phase Estimation.

It explores how quantum phase information can be encoded, processed, and measured to identify the eigenphases associated with a unitary operator, including eigenstates with small initial overlap.

## 05. The Hidden Subgroup Stage

<text>**Topic** : Hidden Subgroup Problem and Symmetry Detection</text>

**Challenge Description**

This challenge investigates the relationship between mathematical symmetry and quantum computational methods.

The objective is to determine whether a given dataset satisfies a specified symmetry associated with a hidden subgroup.

## 06. Diffuse and Conquer

<text>**Topic**: Quantum Singular Value Transformation (QSVT)</text>

**Challenge Description**

This challenge explores solving a diffusion differential equation using quantum computational techniques.

It uses Quantum Singular Value Transformation (QSVT) to process an encoded operator and approximate the required mathematical transformation associated with the diffusion problem.


## 07. Grover's Little Helper

<text>**Topic** : Grover's Search Algorithm with an Auxiliary Qubit</text>

**Challenge Description**

This challenge focuses on implementing Grover's quantum search algorithm using an auxiliary qubit.

It explores how quantum interference and amplitude amplification can be used to identify a target state, with the challenge specifically requiring a single-shot search implementation.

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
│   ├── G1C1_GoalOrNoGoal.pdf
│   ├── GoalOrNoGoal.ipynb
│   └── G1C1GoalOrNoGoal.pdf
│
├── 02-Playing-Period/
│   ├── G1C2_PlayingPeriod.pdf
│   ├── G2S2_PlayingPeriod.ipynb
│   └── G2C2PlayingPeriod.pdf
│
├── 03-Fermionic-VQE/
│   ├── G1C3_FermionicVQEMain.pdf
│   ├── G1S5_FermionicVQE.ipynb
│   └── G1C7FermionicVQC.pdf
│
├── 04-The-Draft-Lottery/
│   ├── G1C4_TheDraftLotteryMain.pdf
│   ├── G1S3_ADraftLottery.ipynb
│   └── G1C3ADraftLottery.pdf
│
├── 05-The-Hidden-Subgroup-Stage/
│   ├── G1C5_The HiddenSubgroupStage.pdf
│   ├── G1S4_TheHiddenSubgroupStage.ipynb
│   └── G1C4HiddenSubgroupStage.pdf
│
├── 06-Diffuse-and-Conquer/
│   ├── G1C6_DiffuseAndConquerMain.pdf
│   ├── G1S6_DiffuseandConquer.ipynb
│   └── G1C6DiffuseAndConquer.pdf
│
└── 07-Grovers-Little-Helper/
    ├── G1C1_GroversLittleHelperMain.md
    ├── G1S7_GroversLittleHelper.ipynb
    └── G1C6GroversLittleHelper.pdf
  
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
