It is optional to install SCARlink in a conda environment that also has R packages Seurat v4 and ArchR installed. If you already have the R packages installed and want to run SCARlink without conda, jump directly to step 2 of installation.

#### 1. Conda setup

To install SCARlink within conda, first create a conda environment:

``` python
conda create -n scarlink-env python=3.8
conda activate scarlink-env
```

Set the priority of conda channels

```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

Install essential R packages

```
conda install -c conda-forge r-seurat r-devtools r-biocmanager
conda install -c bioconda bioconductor-rhdf5 \
                     bioconductor-chromvar \
                     bioconductor-motifmatchr \
                     bioconductor-complexheatmap
```

Install ArchR in the conda environment inside R

``` r
devtools::install_github("GreenleafLab/ArchR", ref="master", repos = BiocManager::repositories())
```

#### 2. SCARlink installation

Download SCARlink from GitHub and install

```
git clone https://github.com/snehamitra/SCARlink.git
pip install -e SCARlink
```

