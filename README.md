# Quantum Machine Learning Workshop — Variational Classifier

> This is a modified version of the PennyLane
> [Variational Classifier demo](https://pennylane.ai/demos/tutorial_variational_classifier),
> adapted into a worksheet/solution format for the workshop.

A hands-on introduction to **variational quantum classifiers** using
[PennyLane](https://pennylane.ai). You will train small quantum circuits to
classify data, working through two encoding strategies:

1. **Parity function** — *basis encoding* of bitstrings into computational
   basis states.
2. **Iris dataset** — *amplitude encoding* of real-valued vectors, plus a look
   at preprocessing, train/validation splits, and generalization.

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
pip install pennylane matplotlib ipykernel
```

(`ipykernel` lets VS Code run the notebooks against your virtual environment.)

### 3. Verify the install

```bash
python -c "import pennylane as qml; qml.about()"
```

You should see PennyLane's version and the available devices (including
`default.qubit`). If that prints without error, you're ready.

---

## Running the workshop

Open the workshop folder in **VS Code** (with the
[Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
and
[Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
extensions installed). Then:

1. Open **`tutorial_worksheet.ipynb`**.
2. In the top-right **Select Kernel** picker, choose the `.venv` interpreter you
   created above.
3. Work through the cells top to bottom, filling in the blanks. Reach for
   `tutorial_sol.ipynb` only when you're stuck.

The notebooks load the datasets from the `data/` folder using relative paths, so
keep the workshop folder open as your workspace root.

---

## Further reading

- [PennyLane documentation](https://docs.pennylane.ai)
- Farhi & Neven (2018), [*Classification with Quantum Neural Networks*](https://arxiv.org/abs/1802.06002)
- Schuld et al. (2018), [*Circuit-centric quantum classifiers*](https://arxiv.org/abs/1804.00633)
