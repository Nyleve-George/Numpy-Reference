# NumPy Reference Notebook: Array Basics and High-Performance Computing

## Overview

This repository contains a comprehensive Jupyter Notebook (`Numpy.ipynb`) designed as a quick-reference guide and practical learning tool for the **NumPy** library in Python.

NumPy is the foundational package for numerical computing in Python. It provides the high-performance `ndarray` (N-dimensional array) object and tools for working with these arrays efficiently. This notebook focuses on NumPy's core object, essential creation routines, indexing techniques, and optimized mathematical operations.

---

## Key Topics Covered

The notebook is structured into four main sections, covering the core knowledge needed for data science and numerical programming:

### I. Fundamentals and Array Creation

* **Importing:** Standard practice (`import numpy as np`).
* **Creation Routines:** `np.array()`, `np.zeros()`, `np.ones()`, `np.full()`.
* **Sequential Generation:** Using `np.arange()` and `np.linspace()`.
* **Array Attributes:** Inspecting arrays with `.shape`, `.dtype`, `.ndim`, and `.size`.
* **Performance:** A detailed comparison highlighting the speed advantage of NumPy (vectorization) over Python lists (iteration).

### II. Indexing, Slicing, and Reshaping

* **Basic Indexing:** Accessing elements in 1D, 2D, and 3D arrays.
* **Slicing:** Selecting contiguous subsets of rows and columns (e.g., `arr[1:3, 2:5]`).
* **Boolean Indexing:** Filtering array elements based on conditional masks (e.g., `arr[arr > 50]`).
* **Fancy Indexing:** Selecting non-contiguous elements using arrays of indices.
* **Reshaping:** Changing array structure with `.reshape()`, `.flatten()`, and `np.newaxis`.

### III. Universal Functions (UFuncs) and Aggregation

* **UFuncs:** Element-wise mathematical operations (e.g., `np.sqrt()`, `np.exp()`, `np.log()`).
* **Global Aggregation:** Calculating summary statistics across the entire array (`np.sum()`, `np.mean()`, `np.std()`, `np.min()`, `np.max()`).
* **Axis Operations (Core Concept):** Performing aggregations across rows (`axis=1`) or columns (`axis=0`).

### IV. Array Manipulation and Broadcasting

* **Joining/Splitting:** Combining arrays with `np.concatenate()`, `np.vstack()`, `np.hstack()`.
* **Broadcasting:** Understanding how arrays of different shapes interact during arithmetic operations (e.g., adding a scalar to a 2D array).
* **Conditional Logic:** Using `np.where()` for conditional element selection.

---

## How to Run the Notebook

### Prerequisites

You need Python and the required libraries installed.

* **Python 3.x**
* **Jupyter Notebook** (or JupyterLab)

### Setup

1.  **Clone the Repository:**
    ```bash
    git clone <your-repo-URL>
    cd numpy-reference-notebook
    ```

2.  **Install Dependencies:**
    ```bash
    pip install numpy jupyter
    ```

3.  **Launch Jupyter:**
    ```bash
    jupyter notebook
    ```

4.  Click on the `Numpy.ipynb` file to open and execute the cells.

---

## Recommended Next Steps for Learning

If you are using this notebook for learning, try the following:

1.  **Complete the Code:** Fill in the suggested code examples for Slicing and Axis Operations.
2.  **Time Comparisons:** Use the `%timeit` magic command in the notebook to empirically verify the performance difference between standard Python operations and NumPy UFuncs.
3.  **Explore Random:** Experiment with the different functions in `np.random` (`.rand()`, `.randn()`, `.normal()`) to understand various distribution types.

---

## 🔗 References

* [NumPy Official Documentation](https://numpy.org/doc/2.3/)
* [Real Python NumPy Tutorials](https://realpython.com/tutorials/numpy/)
* [GeeksforGeeks Python Tutorial](https://www.geeksforgeeks.org/python/python-programming-language-tutorial/)
