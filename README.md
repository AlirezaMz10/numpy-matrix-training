# numpy-matrix-training

A collection of advanced NumPy exercises and practical matrix manipulation examples for scientific computing in Python.

This project includes code for:

- Creating, transforming, and analyzing matrices
- Handling missing data (`np.nan`) and random values
- Structuring heterogeneous results with Python dictionaries (structs) and lists (cells)
- Exporting results in `.mat` format for MATLAB compatibility


## Contents

- `numpy_train.ipynb`: Main Jupyter notebook containing all steps and explanations
- `struct_My.mat`: Dictionary-style results for structured MATLAB compatibility
- `cell_My.mat`: Cell-style results for list-based MATLAB compatibility


## Key Features

- Matrix creation, normalization, and advanced indexing
- Example translation of MATLAB's `struct` and `cell` to Python data structures
- Random value assignment and handling of `NaN` entries
- Saving complex results using `scipy.io.savemat`


## Usage

1. Clone or download this repository
2. Open `numpy_train.ipynb` in JupyterLab or VSCode
3. Run the code cells step-by-step to generate and export results
4. Exported `.mat` files can be loaded in MATLAB for further analysis

## Requirements

- Python 3.x
- NumPy
- SciPy