# Introduction

This document provides a brief overview of the package. For technical details, please refer to [the last chapter of my PhD thesis](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=boNM4acAAAAJ&sortby=pubdate&citation_for_view=boNM4acAAAAJ:5nxA0vEk-isC).

# Installation

To install the package, simply run `poetry install`. It's advised to delete `poetry.lock` before installing for faster installation. You may need to reinstall `mpi4py` by first running `pip remove mpi4py`, and then reinstalling it with a system-recognized `mpicc` (see [link to reinstallation instructions](# Introduction

This document provides a brief overview of the package. For technical details, please refer to [the last chapter of my PhD thesis](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=boNM4acAAAAJ&sortby=pubdate&citation_for_view=boNM4acAAAAJ:5nxA0vEk-isC).

# Installation

To install the package, simply run `poetry install`. It's advised to delete `poetry.lock` before installing for faster installation. You may need to reinstall `mpi4py` by first running `pip remove mpi4py`, and then reinstalling it with a system-recognized `mpicc` (see [link to reinstallation instructions](# Introduction

This document provides a brief overview of the package. For technical details, please refer to [the last chapter of my PhD thesis](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=boNM4acAAAAJ&sortby=pubdate&citation_for_view=boNM4acAAAAJ:5nxA0vEk-isC).

# Installation

To install the package, simply run `poetry install`. It's advised to delete `poetry.lock` before installing for faster installation. You may need to reinstall `mpi4py` by first running `pip remove mpi4py`, and then reinstalling it with a system-recognized `mpicc` (see [link to reinstallation instructions](https://mpi4py.readthedocs.io/en/stable/install.html#envvar-MPI4PY_BUILD_MPICC)). On ICER, `mpi4py` might require a system-installed MPI obtained from its module system.

# Workflow Overview

The code is divided into two main parts, with intermediate scripts and notebooks.

1.  **Station-Side Bootstrapping:** This part performs station-side bootstrapping for all "small" cubes in the study region.  It involves randomly selecting events and performing beamforming multiple times in each cube to gather information. This step requires significant parallelism and is run on CPUs.

2.  **MCMC-based Reliability Estimation:** After beamforming, the results are collected and formatted for the subsequent Markov Chain Monte Carlo (MCMC) step.  The MCMC process estimates the reliability (or "trustworthiness," as termed in my thesis) of events. This step is performed on GPUs for acceleration. Due to its sequential nature, MPI and CPU parallelism are not used; instead, GPU acceleration focuses on matrix calculations.

3.  **Phase Filtering:** Following MCMC, a notebook is used to extract the trustworthiness values and apply them as a threshold to filter phases.

# Detailed Steps

## 1. Prepare Phase Arrival Information

*   **Notebook:** `notebook/prepare_iter1_bf_data.ipynb`
*   **Example Output:** `data/filtered_iteration1.csv` (input file for beamforming)

## 2. Run Beamforming

*   **Script:** `mcmc_beam_forming/beamforming.py`
*   **Example Slurm Script:** `slurm/mcmcbf_bf.sh`
*   **Execution:** Massively parallelized on CPUs.

## 3. Collect Beamforming Results

*   **Script:** `mcmc_beam_forming/collect_bf_result.py`

## 4. Run MCMC

*   **Script:** `mcmc_beam_forming/mcmc.py`
*   **Example Slurm Script:** `slurm/mcmcbf_mcmc.sh`
*   **Execution:** Run on GPU nodes.  Uses a single chain (instead of four) to reduce queueing time.
*   **Memory Considerations:** This step may encounter GPU memory issues at certain iterations (within the loop in the Slurm script). To mitigate this, consider increasing the total number of steps to reduce the number of events processed per step.

## 5. Collect MCMC Results

*   **Notebook:** `notebook/filter_tongml_model_to_iteartion2.ipynb` (demonstrates how to extract trustworthiness values from the MCMC results).)). On ICER, `mpi4py` might require a system-installed MPI obtained from its module system.

# Workflow Overview

The code is divided into two main parts, with intermediate scripts and notebooks.

1.  **Station-Side Bootstrapping:** This part performs station-side bootstrapping for all "small" cubes in the study region.  It involves randomly selecting events and performing beamforming multiple times in each cube to gather information. This step requires significant parallelism and is run on CPUs.

2.  **MCMC-based Reliability Estimation:** After beamforming, the results are collected and formatted for the subsequent Markov Chain Monte Carlo (MCMC) step.  The MCMC process estimates the reliability (or "trustworthiness," as termed in my thesis) of events. This step is performed on GPUs for acceleration. Due to its sequential nature, MPI and CPU parallelism are not used; instead, GPU acceleration focuses on matrix calculations.

3.  **Phase Filtering:** Following MCMC, a notebook is used to extract the trustworthiness values and apply them as a threshold to filter phases.

# Detailed Steps

## 1. Prepare Phase Arrival Information

*   **Notebook:** `notebook/prepare_iter1_bf_data.ipynb`
*   **Example Output:** `data/filtered_iteration1.csv` (input file for beamforming)

## 2. Run Beamforming

*   **Script:** `mcmc_beam_forming/beamforming.py`
*   **Example Slurm Script:** `slurm/mcmcbf_bf.sh`
*   **Execution:** Massively parallelized on CPUs.

## 3. Collect Beamforming Results

*   **Script:** `mcmc_beam_forming/collect_bf_result.py`

## 4. Run MCMC

*   **Script:** `mcmc_beam_forming/mcmc.py`
*   **Example Slurm Script:** `slurm/mcmcbf_mcmc.sh`
*   **Execution:** Run on GPU nodes.  Uses a single chain (instead of four) to reduce queueing time.
*   **Memory Considerations:** This step may encounter GPU memory issues at certain iterations (within the loop in the Slurm script). To mitigate this, consider increasing the total number of steps to reduce the number of events processed per step.

## 5. Collect MCMC Results

*   **Notebook:** `notebook/filter_tongml_model_to_iteartion2.ipynb` (demonstrates how to extract trustworthiness values from the MCMC results).)). On ICER, `mpi4py` might require a system-installed MPI obtained from its module system.

# Workflow Overview

The code is divided into two main parts, with intermediate scripts and notebooks.

1.  **Station-Side Bootstrapping:** This part performs station-side bootstrapping for all "small" cubes in the study region.  It involves randomly selecting events and performing beamforming multiple times in each cube to gather information. This step requires significant parallelism and is run on CPUs.

2.  **MCMC-based Reliability Estimation:** After beamforming, the results are collected and formatted for the subsequent Markov Chain Monte Carlo (MCMC) step.  The MCMC process estimates the reliability (or "trustworthiness," as termed in my thesis) of events. This step is performed on GPUs for acceleration. Due to its sequential nature, MPI and CPU parallelism are not used; instead, GPU acceleration focuses on matrix calculations.

3.  **Phase Filtering:** Following MCMC, a notebook is used to extract the trustworthiness values and apply them as a threshold to filter phases.

# Detailed Steps

## 1. Prepare Phase Arrival Information

*   **Notebook:** `notebook/prepare_iter1_bf_data.ipynb`
*   **Example Output:** `data/filtered_iteration1.csv` (input file for beamforming)

## 2. Run Beamforming

*   **Script:** `mcmc_beam_forming/beamforming.py`
*   **Example Slurm Script:** `slurm/mcmcbf_bf.sh`
*   **Execution:** Massively parallelized on CPUs.

## 3. Collect Beamforming Results

*   **Script:** `mcmc_beam_forming/collect_bf_result.py`

## 4. Run MCMC

*   **Script:** `mcmc_beam_forming/mcmc.py`
*   **Example Slurm Script:** `slurm/mcmcbf_mcmc.sh`
*   **Execution:** Run on GPU nodes.  Uses a single chain (instead of four) to reduce queueing time.
*   **Memory Considerations:** This step may encounter GPU memory issues at certain iterations (within the loop in the Slurm script). To mitigate this, consider increasing the total number of steps to reduce the number of events processed per step.

## 5. Collect MCMC Results

*   **Notebook:** `notebook/filter_tongml_model_to_iteartion2.ipynb` (demonstrates how to extract trustworthiness values from the MCMC results).