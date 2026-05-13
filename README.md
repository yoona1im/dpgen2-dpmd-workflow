# DPGEN2 Machine-Learning Interatomic Potential Workflow
This repository provides a reproducible workflow template for preparing,
validating, and analyzing datasets for machine-learning interatomic potential
training with DPGEN2 and DeePMD-kit.

## Motivation

Machine-learning interatomic potentials require high-quality datasets covering
relevant thermodynamic, structural, and chemical spaces. This project focuses on
dataset auditing, data conversion, active-learning analysis, and workflow
automation for DPGEN2-based potential training.

## Features

- DeePMD/DPGEN2 dataset sanity checks
- Energy, force, virial, and structure distribution analysis
- Train/validation/test split generation
- First-principles labeling job monitoring
- Model deviation analysis for active learning
- LAMMPS short MD validation workflow
- Example configuration templates for DPGEN2 and DeePMD-kit

## Workflow

1. Prepare initial structures
2. Convert first-principles outputs to DeePMD format
3. Audit dataset quality
4. Train initial DP models
5. Run exploration with LAMMPS
6. Analyze model deviation
7. Select candidate configurations
8. Label selected configurations with first-principles calculations
9. Update dataset and iterate

## Repository Structure

See the directory tree above.

## Example Outputs

- Example Outputs
- Energy error distribution
- Force error distribution
- Model deviation histogram
- Prediction vs DFT force parity plot
- ...

## Notes

This repository uses toy or anonymized data only. Real research datasets are not
included.

