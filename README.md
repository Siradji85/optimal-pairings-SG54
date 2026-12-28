# Optimal Pairings on SG54 Elliptic Curves

This repository contains the **SageMath** verification scripts accompanying our research paper on **optimal pairings** for pairing-friendly elliptic curves of the **SG54** family (`SG54a`, `SG54b`, and `SG54c`).

## Repository Contents

* **`optimal pairing SG54a et SG54b.txt`**: SageMath scripts for computing optimal pairing formulas, lattice reduction (LLL) to find short vectors, Frobenius endomorphisms, Miller loop construction, and final exponentiation for curves **SG54a** and **SG54b**.
* **`Optimal pairings SG54c.txt`**: SageMath scripts for computing optimal pairing formulas, short vector search, Frobenius endomorphisms, Miller loop optimization, and final exponentiation for curve **SG54c**.

## Requirements & Usage

* **Software:** [SageMath](https://sagemath.org) (version 9.3).

To reproduce our computations:
1. Download or copy the contents of the desired `.txt` file.
2. Paste and run the code in a **SageMath** terminal or Jupyter Notebook, or execute it from a terminal after renaming the file with a `.sage` extension:
   ```bash
   sage script_name.sage
   ```

