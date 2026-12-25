# Group 3 – Synthesis & Control
#### QHack 2026 | Xanadu × PennyLane

<p align="center">
<img src="https://img.shields.io/badge/QHack-2026-blueviolet" alt="QHack 2026">
<img src="https://img.shields.io/badge/Organizer-Xanadu-blue" alt="Xanadu">
<img src="https://img.shields.io/badge/Framework-PennyLane-orange" alt="PennyLane">
<img src="https://img.shields.io/badge/Language-Python-yellow" alt="Python">
<img src="https://img.shields.io/badge/Domain-Quantum%20Computing-purple" alt="Quantum Computing">
</p>

## About Group 3 – Synthesis & Control

Synthesis & Control is the third and final group of the QHack 2026 quantum computing competition, organized by Xanadu.

This group focuses on exploring quantum neural networks, quantum circuit synthesis, quantum resource estimation, quantum measurements, positive operator-valued measures (POVMs), and quantum control techniques.

The challenges explore variational quantum neural networks, resource estimation using different configurations, quantum optimization, POVM implementation, and pulse optimization for controlling quantum systems.

This repository documents my solutions, mathematical derivations, hands-on calculations, PennyLane implementations, and experimental results for all nine challenges.

## Challenge Overview

Group 3 consists of nine challenges covering different aspects of quantum circuit synthesis, resource estimation, quantum measurements, and quantum control.

| No. | Challenge Name | Description |
| --- | --- | --- |
|01 |	My First Quantum Neural Network |	Construct and implement a quantum neural network using parameterized quantum circuits. |
| 02 | Personal Best (Bronze)	| Explore quantum resource estimation and circuit resource analysis at the Bronze level. |
| 03 | Same Kit, Different Number |	Investigate quantum resource estimation with different computational configurations.|
| 04 | Break the Tie |	Explore quantum computation and optimization involving a tie-breaking problem. |
| 05 | Personal Best (Silver)| Extend the quantum resource estimation challenge with Silver-level requirements.|
| 06 | The Salary Cap |	Explore resource constraints and optimization in quantum computing.|
| 07 | Implementing POVMs | Implement positive operator-valued measures for generalized quantum measurements.|
| 08 | Personal Best (Gold) |Tackle the advanced Gold-level quantum resource estimation challenge. |
| 09 | Pulse Optimization |	Optimize quantum control pulses to achieve desired quantum operations.|

## Challenge Implementations

Each challenge is documented through four major components:

- Problem Statement: Understanding the original competition problem and its requirements.
- Mathematical Foundation: Exploring the theoretical concepts and mathematical principles.
- Hand Calculations: Deriving results manually with step-by-step mathematical calculations.
- Implementation & Results: Developing the solution using Python and PennyLane and analyzing the output.

### 01. My First Quantum Neural Network

**Topic**: Quantum Neural Networks and Variational Quantum Circuits

**Challenge Description**

This challenge introduces the implementation of a quantum neural network using PennyLane.

Quantum neural networks combine quantum circuits with machine learning principles to process information using quantum states and parameterized quantum operations.

The challenge explores quantum circuit construction, parameter optimization, quantum measurements, and the fundamentals of variational quantum machine learning.

### 02. Personal Best (Bronze)

**Topic**: Quantum Resource Estimation – Bronze Level

**Challenge Description**

This challenge introduces quantum resource estimation and the analysis of quantum computational requirements.

Resource estimation helps determine the computational resources required to execute quantum algorithms.

The challenge explores the fundamental concepts of quantum circuit resources and the evaluation of computational requirements using PennyLane tools.

### 03. Same Kit, Different Number

**Topic**: Quantum Resource Estimation and Computational Scaling

**Challenge Description**

This challenge explores how quantum computational resources change under different problem configurations.

Quantum resource estimation involves understanding the relationship between circuit structure, computational requirements, and the resources needed to execute quantum algorithms.

The challenge focuses on analyzing resource requirements and understanding how changes in computational parameters influence quantum resource estimates.

### 04. Break the Tie

**Topic**: Quantum Computation and Optimization

**Challenge Description**

This challenge explores a quantum computational problem involving a tie-breaking scenario.

It focuses on understanding the problem requirements, constructing the appropriate quantum computational approach, and implementing the required solution using PennyLane.

The challenge provides practical experience in translating a problem into a quantum programming implementation.

### 05. Personal Best (Silver)

**Topic**: Advanced Quantum Resource Estimation – Silver Level

**Challenge Description**

This challenge extends the Personal Best resource estimation series to the Silver difficulty level.

It explores the analysis of quantum computational resources and the requirements associated with more advanced quantum circuit configurations.

The challenge develops a deeper understanding of quantum resource estimation and the tools available in the PennyLane ecosystem.

### 06. The Salary Cap

**Topic**: Quantum Resource Constraints and Optimization

**Challenge Description**

This challenge explores a problem involving computational constraints and resource allocation.

Quantum computing requires careful consideration of available computational resources when designing and executing quantum algorithms.

The challenge focuses on understanding resource limitations, evaluating computational requirements, and implementing the required solution using quantum computing techniques.

### 07. Implementing POVMs

**Topic**: Positive Operator-Valued Measures and Quantum Measurement Theory

**Challenge Description**

This challenge focuses on implementing Positive Operator-Valued Measures (POVMs), which provide a generalized framework for quantum measurements.

Unlike projective measurements, POVMs allow quantum measurements to be represented using a broader collection of measurement operators.

The challenge explores measurement operators, completeness conditions, quantum state transformations, and the implementation of generalized measurements using PennyLane.

It provides practical insight into quantum measurement theory and its applications in quantum information processing.

### 08. Personal Best (Gold)

**Topic**: Advanced Quantum Resource Estimation – Gold Level

**Challenge Description**

This challenge represents the advanced level of the Personal Best quantum resource estimation series.

It focuses on analyzing the computational resources required for more demanding quantum algorithms and circuit configurations.

The challenge develops an understanding of advanced resource estimation, quantum circuit complexity, and the evaluation of computational requirements.

### 09. Pulse Optimization

**Topic**: Quantum Optimal Control and Pulse Optimization

**Challenge Description**

This challenge focuses on optimizing control pulses to achieve desired quantum operations.

Quantum control involves manipulating quantum systems through carefully designed external control fields and pulse sequences.

Pulse optimization helps identify suitable control parameters that drive a quantum system toward a desired target state or quantum operation.

The challenge explores quantum dynamics, control parameters, optimization techniques, and pulse-based quantum circuit implementation using PennyLane.

## Technologies & Tools

| Technology	| Purpose |
|---|---|
| Python |	Programming and implementation |
| PennyLane |	Quantum circuit development, simulation, and optimization |
| NumPy |	Numerical computation and linear algebra |
| SciPy	| Scientific computing and optimization |
| JAX | Differentiable programming and numerical optimization |
| Jupyter Notebook | Interactive coding and hand calculations |

## Repository Structure

```text
Group-3-Synthesis-and-Control/
│
├── README.md
│
├── 01-My-First-Quantum-Neural-Network/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 02-Personal-Best-Bronze/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 03-Same-Kit-Different-Number/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 04-Break-the-Tie/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 05-Personal-Best-Silver/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 06-The-Salary-Cap/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 07-Implementing-POVMs/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
├── 08-Personal-Best-Gold/
│   ├── Problem-Statement.pdf
│   ├── Implementation.ipynb
│   ├── Calculations.pdf
│   └── Results/
│
└── 09-Pulse-Optimization/
    ├── Problem-Statement.pdf
    ├── Implementation.ipynb
    ├── Calculations.pdf
    └── Results/
```

## Key Learning Outcomes

Working through Group 3 provides practical exposure to:

- Quantum neural networks.
- Variational quantum circuits.
- Quantum machine learning.
- Parameterized quantum circuit optimization.
- Quantum resource estimation.
- Quantum circuit complexity.
- Computational resource analysis.
- Quantum optimization techniques.
- Resource-constrained quantum computation.
- Quantum measurement theory.
- Positive Operator-Valued Measures (POVMs).
- Generalized quantum measurements.
- Quantum information processing.
- Quantum optimal control.
- Pulse optimization.
- Quantum system dynamics.
- Numerical optimization techniques.
- Mathematical analysis of quantum circuits.
- Quantum simulation using PennyLane.

## References & Learning Resources

- QHack 2026 – Official Competition
- Xanadu – Quantum Computing
- PennyLane Documentation
- PennyLane Codebook
- PennyLane Demonstrations
- Quantum Neural Networks.
- Quantum Resource Estimation.
- Quantum Measurement and Quantum Information.
- Positive Operator-Valued Measures.
- Quantum Optimal Control.
- Quantum Pulse Optimization.

## Acknowledgement

I would like to express my sincere gratitude to Xanadu and the PennyLane team for organizing QHack 2026 and providing an excellent opportunity to explore advanced quantum computing through practical challenges.

Working on these challenges has been a valuable learning experience, allowing me to connect mathematical theory with quantum neural networks, quantum circuit synthesis, resource estimation, generalized measurements, and quantum control.

- Author Name: Shreya Palase
- Team Name: QuantumSolo2026
- Competition: QHack 2026
- Organizer: Xanadu
- Framework: PennyLane
- Group: Group 3 – Synthesis & Control
- Challenges Solved: 6/9

<p align="center">
<b>Designed, Developed & Documented with ❤️ Quantum Computing</b>
<br>
<i>Synthesizing, Controlling & Exploring the Quantum World. ⚛️</i>
</p>
