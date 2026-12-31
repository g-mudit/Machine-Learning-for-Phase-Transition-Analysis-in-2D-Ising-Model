# Machine Learning for Phase Transition Analysis in the 2D Ising Model

This repository contains the code, results, and literature associated with a study of phase-transition analysis in the two-dimensional (2D) Ising model using Monte Carlo simulation and machine learning.

## Project Overview

The 2D Ising model is a statistical-mechanics model used to study magnetic ordering and phase transitions. This project investigates the transition between ordered and disordered regimes using Monte Carlo-generated spin configurations and several data-analysis and machine-learning techniques.

The theoretical critical temperature for the square-lattice 2D Ising model with coupling constant and Boltzmann constant set to 1 is

\[
T_c = \frac{2}{\ln(1 + \sqrt{2})} \approx 2.269185.
\]

## Project Structure

```text
.
├── Code/
│   └── Jupyter notebooks and Python scripts
├── Results/
│   ├── figures/
│   ├── plots/
│   └── result_tables/
├── Literature/
│   ├── papers/
│   ├── notes/
│   └── references.bib
└── README.md
```

The folder names are intended as follows:

- **Code/** — simulation, analysis, and machine-learning notebooks/scripts.
- **Results/** — final plots, figures, and result tables used in the report and presentation.
- **Literature/** — papers, reading notes, and bibliography.

## Methods and Experiments

The project includes the following components:

1. **Monte Carlo simulation:** Generate spin configurations using the Wolff cluster algorithm for multiple lattice sizes and temperatures.
2. **Thermodynamic analysis:** Examine physical observables, including energy, magnetisation, heat capacity, and Binder cumulant, to study critical behaviour.
3. **PCA and K-Means:** Explore the structure of spin configurations in a reduced feature space and examine the relationship between the dominant principal component and magnetisation.
4. **Spin-shuffling experiment:** Shuffle spin positions while preserving the magnetisation of each configuration to investigate the role of spatial correlations.
5. **Convolutional autoencoder:** Learn a low-dimensional representation of spin configurations and analyse its relationship with physical quantities.
6. **Support vector machine:** Use configuration-level features to distinguish ordered and disordered regimes and estimate a finite-size critical-temperature indicator.
7. **Lattice-size transfer:** Evaluate a clustering-based transition indicator on a larger lattice using a model trained on smaller lattice sizes.

## Dataset

The simulations cover:

- Lattice sizes: `L = 16, 32, 64`
- Temperature range: `1.5` to `3.5`
- Number of temperature points: `201`
- Temperature spacing: `0.01`
- Configurations per temperature and lattice size: `1000`
- Spin values: `-1` and `+1`

The generated configurations and other large intermediate data files may not be included in this repository. Refer to the notebooks for the simulation and data-generation workflow.

## Key Findings

- Binder-cumulant crossings for different lattice-size pairs occur close to the theoretical critical temperature.
- The leading principal component is strongly associated with the global magnetisation of the spin configurations.
- K-Means identifies three reproducible configuration groups, which approximately correspond to negative, near-zero, and positive magnetisation. These are configuration-space clusters, not three distinct thermodynamic phases.
- Spin shuffling preserves the global magnetisation while changing the energy and spatial arrangement, helping assess what the PCA/K-Means representation captures.
- The autoencoder's dominant latent representation is strongly correlated with magnetisation.
- The SVM provides a classifier-based estimate of the critical region; this estimate is a finite-size indicator rather than an exact, model-independent determination of the critical temperature.
- The clustering-based transition proxy moves closer to the theoretical value as the lattice size increases in the tested setup.

For the numerical values, plots, and detailed discussion, see the notebooks in `Code/` and the corresponding material in `Results/`.

## Getting Started

### Requirements

The notebooks use Python and common scientific-computing and machine-learning libraries. Depending on the notebook, the environment may require:

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- scikit-learn
- PyTorch
- Jupyter Notebook or JupyterLab

Install the libraries required by the notebook you want to run. For example:

```bash
pip install numpy pandas matplotlib scipy scikit-learn torch jupyter
```

### Running the notebooks

1. Clone this repository:

   ```bash
   git clone [https://github.com/g-mudit/Machine-Learning-for-Phase-Transition-Analysis-in-2D-Ising-Model.git](https://github.com/g-mudit/Machine-Learning-for-Phase-Transition-Analysis-in-2D-Ising-Model.git)
   cd Machine-Learning-for-Phase-Transition-Analysis-in-2D-Ising-Model
   ```

2. Install the required dependencies.
3. Open the relevant notebook from the `Code/` folder in Jupyter or VS Code.
4. These are files downloaded from Kaggle, please [download dataset](https://www.kaggle.com/datasets/gmudit/spin-configuration-of-ising-model) and update modified file path.
5. Follow the cells in order.

## References

The project draws on the following works:

1. L. Onsager, “Crystal Statistics. I. A Two-Dimensional Model with an Order-Disorder Transition,” *Physical Review*, 1944.
2. U. Wolff, “Collective Monte Carlo Updating for Spin Systems,” *Physical Review Letters*, 1989.
3. X. Wang, 2016 — work on using unsupervised machine learning to study phase transitions.
4. P. J. Wetzel, “Unsupervised learning of phase transitions: From principal component analysis to variational autoencoders,” *Physical Review E*, 2017.

See `Literature/references.bib` for the bibliography details, if available.
