Welcome to the conda-smithy wiki!

# Set up on macOS

1. clone repo
2. [install miniconda](https://docs.anaconda.com/free/miniconda/miniconda-install/) from their website or use [homebrew](https://formulae.brew.sh/cask/miniconda) 
3. Reload terminal
4. `conda env create`
5. `conda activate conda-smithy`
6. `which python` -> should point to a conda env specific python
7. `python -m pip install .`
8. run tests with `pytest`