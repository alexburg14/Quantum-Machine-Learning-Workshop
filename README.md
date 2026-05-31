# Quantum Machine Learning Workshop — Variational Classifier

A hands-on introduction to **variational quantum classifiers** using
[PennyLane](https://pennylane.ai). You will train small quantum circuits to
classify data, working through two encoding strategies:

1. **Parity function** — *basis encoding* of bitstrings into computational
   basis states.
2. **Iris dataset** — *amplitude encoding* of real-valued vectors, plus a look
   at preprocessing, train/validation splits, and generalization.

Adapted from the PennyLane
[Variational Classifier demo](https://pennylane.ai/qml/demos/tutorial_variational_classifier/).

---

## Contents

| File | Description |
|------|-------------|
| `tutorial_worksheet.ipynb` | **Start here.** Fill-in-the-blank exercises. |
| `tutorial_sol.ipynb` | Complete worked solutions — peek if you get stuck. |
| `data/` | The parity and Iris datasets. |

---

## Prerequisites

- **Python 3.9–3.11** (3.10 recommended)
- Basic familiarity with Python and NumPy
- No prior quantum computing experience required

Check your Python version:

```bash
python --version
```

---

## Installation

### 1. (Recommended) Create a virtual environment

Keeping the workshop dependencies isolated avoids clashes with other projects.

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python -m venv .venv
source .venv/bin/activate
```

> If PowerShell blocks activation with a script-execution error, run once:
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

### 2. Install the dependencies

```bash
pip install --upgrade pip
pip install pennylane matplotlib jupyter
```

### 3. Verify the install

```bash
python -c "import pennylane as qml; qml.about()"
```

You should see PennyLane's version and the available devices (including
`default.qubit`). If that prints without error, you're ready.

---

## Running the workshop

From the workshop folder, launch Jupyter:

```bash
jupyter notebook
```

(or `jupyter lab` if you prefer). Then open **`tutorial_worksheet.ipynb`** and
work through the cells top to bottom, filling in the blanks. Reach for
`tutorial_sol.ipynb` only when you're stuck.

---

## Data paths — please read

The notebooks load the datasets with paths like:

```python
np.loadtxt("variational_classifier/data/parity_train.txt", ...)
```

but in this repo the files live in a top-level **`data/`** folder. Before
running, do **one** of the following:

- **Option A (quick):** update the three `np.loadtxt(...)` calls to use
  `data/parity_train.txt`, `data/parity_test.txt`, and
  `data/iris_classes1and2_scaled.txt`, **or**
- **Option B:** create the folder `variational_classifier/data/` and move the
  three `.txt` files into it so the existing paths work as written.

Always launch Jupyter from the workshop root so the relative paths resolve.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `ModuleNotFoundError: No module named 'pennylane'` | Activate your venv, then `pip install pennylane`. |
| `FileNotFoundError: ...parity_train.txt` | See **Data paths** above. |
| Plots don't appear | Ensure the first cell `%matplotlib inline` has run; restart the kernel. |
| Kernel uses the wrong Python | In Jupyter: *Kernel → Change kernel*, or install a kernel from your venv with `python -m ipykernel install --user --name qml-workshop`. |

---

## Further reading

- [PennyLane documentation](https://docs.pennylane.ai)
- Farhi & Neven (2018), [*Classification with Quantum Neural Networks*](https://arxiv.org/abs/1802.06002)
- Schuld et al. (2018), [*Circuit-centric quantum classifiers*](https://arxiv.org/abs/1804.00633)
