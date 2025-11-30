# Correlation Matrix Adjustment Methods

This repository contains implementations of methods for adjusting correlation matrices to ensure they are positive semidefinite and valid for use in financial applications.

## Overview

The project implements two methods for adjusting correlation matrices:

1. **Spectral Decomposition Method**: Adjusts eigenvalues to ensure positive semidefiniteness
2. **Alternating Projection Method**: Uses iterative projections to find the nearest valid correlation matrix

## Project Structure

```
AF_Spect_Corr_Matrix_MA/
├── 01_Main.ipynb          # Main notebook with exercises and implementations
├── Data_HW-20251130/      # Data directory
│   ├── set_1.xlsx
│   ├── set_2.xlsx
│   └── set_3.xlsx
├── README.md              # This file
├── requirements.txt       # Python dependencies
└── .gitignore            # Git ignore rules
```

## Requirements

- Python 3.10+
- Jupyter Notebook
- See `requirements.txt` for detailed dependencies

## Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd AF_Spect_Corr_Matrix_MA
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Open the `01_Main.ipynb` notebook in Jupyter to run the exercises:

1. **Exercise 1**: Calculate correlation matrices for different datasets and check if they need adjustment
2. **Exercise 2**: Implement and test the two adjustment methods

### Example Usage

```python
import pandas as pd
import numpy as np
from scipy.linalg import eigh, norm
import copy

# Load data
df_set_1 = pd.read_excel('./Data_HW-20251130/set_1.xlsx').set_index('Data').sort_index()

# Calculate correlation matrix
corr_set_1 = df_set_1.corr().values

# Check if adjustment is needed
eigenvals, _ = eigh(corr_set_1)
needs_adjustment = np.min(eigenvals) < 0

# Apply Spectral Decomposition Method
corr_adj = spectral_decomposition_method(corr_set_1)

# Apply Alternating Projection Method
corr_adj_apm, iterations, distance = alternating_projection_method(corr_set_1)
```

## Methods

### Spectral Decomposition Method

Adjusts a correlation matrix by:
1. Performing eigenvalue decomposition
2. Replacing negative eigenvalues with a small positive value (ε)
3. Reconstructing the matrix
4. Normalizing to ensure ones on the diagonal

**Parameters:**
- `corr_matrix`: Correlation matrix (numpy array)
- `epsilon`: Small parameter ε>0 (default: 10^-8)

**Returns:**
- Adjusted correlation matrix

### Alternating Projection Method

Uses Dykstra's algorithm with alternating projections onto:
1. The positive semidefinite cone (S_n^+)
2. The set of matrices with unit diagonal (U)

**Parameters:**
- `corr_matrix`: Correlation matrix (numpy array)
- `tolerance`: Convergence tolerance (default: 10^-12)
- `tau`: τ parameter for eigenvalue threshold (default: 10^-8)

**Returns:**
- Adjusted correlation matrix
- Number of iterations
- Distance from original matrix

## Exercises

### Exercise 1
- Read data from Excel files
- Calculate correlation matrices for each dataset
- Determine if matrices need adjustment by checking eigenvalues

### Exercise 2
- Implement Spectral Decomposition Method
- Implement Alternating Projection Method
- Test both methods on the datasets

## Dependencies

- `pandas`: Data manipulation and Excel file reading
- `numpy`: Numerical computations
- `scipy`: Linear algebra functions (eigenvalue decomposition, norms)
- `openpyxl`: Excel file support for pandas

## Author

Kamil Kashif (student ID: 428629)

## Notes

- Correlation matrices must be positive semidefinite (all eigenvalues ≥ 0)
- Negative eigenvalues indicate the matrix needs adjustment
- Both methods preserve the structure while ensuring mathematical validity

