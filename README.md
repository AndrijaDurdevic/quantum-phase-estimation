# Quantum Phase Estimation (Qiskit)

A Jupyter notebook that explains and implements the **quantum phase estimation** (QPE) algorithm in
[Qiskit](https://www.qiskit.org/). Written as a seminar for the *Quantum Computing* (*Kvantno računanje*)
course at the Faculty of Science, University of Zagreb (February 2023).

The notebook text is in **Croatian**; code comments are mostly in English.

Notebook: [`OdredjivanjeFaze.ipynb`](OdredjivanjeFaze.ipynb) (*Određivanje faze* = "phase estimation")

## Contents

| Section | What it covers |
|---|---|
| Introduction | The problem: for a unitary *U* with eigenvector \|ψ⟩, estimate θ in *U*\|ψ⟩ = e<sup>2πiθ</sup>\|ψ⟩ |
| 1. Idea | The general QPE circuit (counting register + eigenstate register); intuition via counting in the Fourier basis; step-by-step derivation: set-up, Hadamard superposition, controlled-*U*<sup>2<sup>j</sup></sup> operations, inverse QFT, measurement |
| 2. Example: T gate | Builds a 3-counting-qubit circuit with controlled phase gates, an inverse QFT (`qft_dagger`) and measurement; simulates it on the Aer simulator |
| 3. Example: CNOT gate | Same circuit with CNOT as *U* and \|−⟩ as the eigenstate |
| 4. Higher precision | A gate with θ = 1/3, which 3 counting qubits cannot represent exactly; repeated with 5 counting qubits to show the improved estimate |
| 5. Real hardware | Code to run the T-gate circuit on an IBM Quantum device (`ibmq_belem`) and a discussion of the noisy result |
| #. IBMQ | Short instructions for creating an IBM Quantum account and saving an API token (the notebook only contains the placeholder `MY_API_TOKEN`) |
| 6. References | Qiskit Textbook, M. Kazalicki's lecture notes on quantum computing (PMF Zagreb), Nielsen & Chuang |

## Results recorded in the notebook

The circuit diagrams and simulator histograms are saved in the notebook outputs:

- **T gate** (3 counting qubits, 2048 shots): the only outcome is `001`, giving θ = 1/2³ = 1/8, as expected.
- **CNOT gate** (3 counting qubits, 2048 shots): the only outcome is `100`, giving θ = 4/8 = 1/2, i.e. eigenvalue −1.
- **θ = 1/3, 3 counting qubits** (4096 shots): the most likely outcomes are `010` and `011`, i.e. θ ≈ 0.25 or
  0.375 (25 % and 13 % error).
- **θ = 1/3, 5 counting qubits** (4096 shots): the most likely outcomes are `01011` and `01010`, i.e. θ ≈ 0.344
  or 0.313 (3 % and 6 % error).

The cells for the real-hardware run (section 5) have no saved output, so the hardware histogram is not part of
the notebook; only the text discussing it is.

## Qiskit version

The notebook was written in Google Colab and installs Qiskit with an unpinned `!pip install qiskit`; the exact
version is **not recorded** in the notebook. It uses the API that was current in early 2023 (Qiskit 0.4x, i.e.
Qiskit Terra 0.23):

- `from qiskit import IBMQ, Aer, assemble` and `qiskit.tools.monitor.job_monitor`
- `IBMQ.save_account` / `IBMQ.load_account` / `IBMQ.get_provider` (the `qiskit-ibmq-provider` package)
- `assemble(...)` followed by `backend.run(qobj)`
- `QuantumCircuit.cnot`

All of these have since been deprecated and removed (most of them in Qiskit 1.0), so **the notebook will not run unmodified on
Qiskit ≥ 1.0**. The IBM Quantum service it connects to through `IBMQ` has also been retired since, so section 5
cannot be re-run as written; the simulator sections (2–4) work with the legacy versions below.

## Running it

Use a separate environment with Python 3.10 (older Qiskit releases do not support recent Python versions) and
install the pinned legacy packages:

```sh
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook OdredjivanjeFaze.ipynb
```

`requirements.txt` pins `qiskit==0.41.0`, the Qiskit metapackage release from the time the notebook was written,
and `numpy<2`, since NumPy 2 is not compatible with Qiskit releases of that period. Skip the `!pip install` cell
when running locally.

Alternatively, open the notebook in Google Colab and change the first code cell to
`!pip install qiskit==0.41.0 ipywidgets`.
