# Computational tools for tuning and analysis of biophysical neural circuit models

**Author:** Nikita Novikov
**Year:** 2026

This repository provides an overview of computational tools I developed for tuning, dissecting, and analyzing biophysically detailed neural circuit models. The tools share an open-loop and surrogate-modeling approach: selected recurrent pathways are replaced by inputs from surrogate spike-generating populations that preserve the original connectivity properties while removing feedback.

## Tools

### [Transfer Matrix Analyzer](https://github.com/niknovikov19/transfer-mat-analyzer)

A documented NetPyNE toolbox for estimating frequency-dependent transfer coefficients by probing isolated neurons or populations with oscillatory inputs. The resulting transfer matrix is used to predict relative oscillation amplitudes and phases in recurrent networks and to evaluate the roles of individual connections. The repository includes a worked excitatory–inhibitory network example and comparison with full-network simulations.

**Status:** Documented research software; earlier version of methods now being extended.

### [Subnet Builder](https://github.com/niknovikov19/subnet-builder)

A general tool for modifying NetPyNE models by replacing selected recurrent connections with inputs from surrogate spike-generating populations. It supports pathway freezing, subnetwork isolation, and partial or gradual transitions between surrogate and recurrent connectivity.

**Status:** Actively used in ongoing work on tuning and analyzing a biophysical model of auditory thalamocortical circuitry. A manuscript describing surrogate-based baseline-regime tuning is in preparation.

### [Response Predictor](https://github.com/niknovikov19/resp-predictor)

Development repository for methods that use open-loop simulations and effective-connectivity matrices to predict network responses to perturbations. It also contains ongoing work on transfer-matrix, phase-response, entrainment, and stimulus-jitter analyses.

**Status:** Research in progress.

### [Simulation Data Analyzer](https://github.com/niknovikov19/sim-data-analyzer)

Reusable tools for systematic processing of NetPyNE simulations and parameter batches, including firing-rate, spike, spectral, LFP/CSD, and xarray-based analyses.

**Status:** Active utility and analysis code.
