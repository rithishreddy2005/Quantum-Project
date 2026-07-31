# Deutsch–Jozsa Algorithm Simulation with Room-Temperature NV Center Noise

## Overview

This project implements the **Deutsch–Jozsa quantum algorithm** using **Qiskit** and simulates its execution on a noisy quantum system modeled after **room-temperature Nitrogen-Vacancy (NV) centers in diamond**.

The project compares ideal quantum computation with realistic noisy execution by incorporating amplitude damping, phase damping, and depolarizing noise models.

---

## Features

- Implementation of the Deutsch–Jozsa Algorithm
- Supports both 1-qubit and 2-qubit cases
- Constant and balanced oracle simulation
- Ideal quantum circuit execution
- Room-temperature NV-center inspired noise model
- Success probability analysis under varying coherence times (T2)
- Histogram visualization of measurement outcomes
- Performance analysis using Qiskit Aer Simulator

---

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib

---

## Installation

Clone the repository

```bash
git clone https://github.com/your-username/deutsch-jozsa-nv-simulation.git
cd deutsch-jozsa-nv-simulation
```

Install the required packages

```bash
pip install qiskit qiskit-aer matplotlib numpy
```

---

## Project Structure

```
.
├── deutsch_jozsa.py
├── README.md
└── requirements.txt
```

---

## Algorithm Workflow

1. Construct Deutsch–Jozsa phase oracle
2. Prepare qubits using Hadamard gates
3. Execute oracle
4. Apply final Hadamard transformation
5. Measure qubits
6. Run ideal simulation
7. Apply NV-center inspired noise model
8. Evaluate success probability under different T2 coherence times

---

## Noise Model

The simulation approximates a room-temperature NV-center using:

- Amplitude Damping
- Phase Damping
- Depolarizing Noise

Parameters:

| Parameter | Value |
|-----------|--------|
| T1 | 5 ms |
| Initial T2 | 200 μs |
| Gate Time | 100 ns |
| Two-Qubit Depolarizing Error | 1% |

---

## Simulation Results

### Ideal Simulation

| Test Case | Output |
|-----------|---------|
| 1-Qubit Constant | 0 |
| 1-Qubit Balanced | 1 |
| 2-Qubit Constant | 00 |
| 2-Qubit Balanced | 10 |

Example Output

```
1-const: {'0': 1024}
1-bal: {'1': 1024}
2-const: {'00': 1024}
2-bal: {'10': 1024}
```

---

### Noisy Simulation

Example Output

```
Noisy (NV-like) simulation:
{'10': 2048}
```

The noisy simulation demonstrates that the Deutsch–Jozsa algorithm remains highly reliable under the chosen NV-center inspired noise parameters.

---

## Success Probability Analysis

The project evaluates algorithm performance by varying the coherence time (T2) and measuring the probability of correctly identifying a balanced function.

The generated graph illustrates:

- Success Probability vs T2
- Impact of decoherence on quantum algorithm performance

---

## How to Run

Execute

```bash
python deutsch_jozsa.py
```

The program will

- Build Deutsch–Jozsa circuits
- Execute ideal simulations
- Execute noisy simulations
- Display measurement histograms
- Plot Success Probability vs T2

---

## Applications

- Quantum Computing Education
- Quantum Algorithm Simulation
- Noise Analysis
- Quantum Error Modeling
- NV-Center Research
- Quantum Information Processing

---

## Future Improvements

- Support higher-qubit Deutsch–Jozsa circuits
- Compare NV centers with superconducting qubits
- Integrate IBM Quantum hardware
- Implement quantum error correction
- Add interactive visualization dashboard

---

## References

- David Deutsch and Richard Jozsa, *Rapid Solution of Problems by Quantum Computation*
- Qiskit Documentation
- IBM Quantum
- Nitrogen-Vacancy Center Quantum Computing Literature

---

## Author

**K Rithish Reddy**

Bachelor of Technology (Computer Science and Engineering)
