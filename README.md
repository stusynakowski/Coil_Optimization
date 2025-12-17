# Coil Optimization with SIMSOPT and PyTorch

This repository contains Jupyter notebooks for optimizing stellarator coils using the [SIMSOPT](https://github.com/hiddenSymmetries/simsopt) framework and PyTorch.

## Notebooks

### 1. `simsopt_coil_tutorial.ipynb`
A tutorial notebook introducing the basic concepts of coil representation and optimization in SIMSOPT.
*   **Topics**: `CurveXYZFourier`, coil visualization, magnetic field calculation (Biot-Savart), and simple optimization using `scipy` (or manual steps).
*   **Dependencies**: `numpy`, `matplotlib`.

### 2. `stage_two_optimization_pytorch.ipynb`
Demonstrates "Stage II" coil optimization (finding coils that generate a specific target normal field on a given surface) using **PyTorch** as the optimization engine.
*   **Key Features**: 
    *   Uses a custom PyTorch `autograd.Function` to interface with SIMSOPT's C++ derivatives.
    *   Optimizes coil shapes to minimize squared flux on a target plasma surface.
    *   Uses `LBFGS` optimizer.

### 3. `stage_two_optimization_pytorch_rotated.ipynb`
Similar to the standard PyTorch optimization, but enforces **rotational symmetry** between coils.
*   **Key Features**:
    *   Uses `RotatedCurve` to define coils as rotated versions of a single base coil.
    *   Reduces the number of degrees of freedom (DOFs) significantly.

### 4. `stage_two_optimization_pytorch_uniform_coils_isometic_changes.ipynb`
Advanced optimization that allows for **isometric transformations** (rotation and translation) of a base coil shape.
*   **Key Features**:
    *   Defines a custom `TransformedCurve` class.
    *   Optimizes the position and orientation (6 DOFs per coil) of a fixed coil shape, or combines shape optimization with rigid body transformations.

## Setup and Requirements

These notebooks rely on a local copy of the `simsopt` library located in `simsopt-master/`. Ensure that `simsopt` and its compiled C++ extension (`simsoptpp`) are correctly built and accessible.

### Python Dependencies

You can install the necessary Python packages using the provided requirement files.

**For the Tutorial:**
```bash
pip install -r requirements_tutorial.txt
```

**For the PyTorch Optimization Notebooks:**
```bash
pip install -r requirements_pytorch.txt
```

### Running the Notebooks

Start the Jupyter server:
```bash
jupyter notebook
```
Then open the desired notebook from the dashboard.
