# Developer intructions

## PEWO package directories

## Step by step addition of a new placement software in PEWO

You can code a new PEWO module to add your own placement software in the package and use existing workflows. Such addition is done in 3 steps. Below, we take as an examples the addition of the recent APPLES software (Balaban et al, 2019).

### 1. Make the new software available to workflow environment

The binary of your program needs to be accessible to the snakemake engine. This can be done in three different ways, the latest being more compatible with early developement stages:

* **A conda package**

If your software is available on a conda channel, just add the corresponding channel and the package name to the PEWO environment definition, which is located in `env/environement.yaml` . For instance, adding RAPPAS required to add the following lines:

```
name: PEWO
channels:
  - bioconda
dependencies:
  - rappas
```


* **A pip package**

APPLES is currently not available on any conda repository. It is however installable as a _pip_ package. Conda allows pip environment encapsulation and the package can be directly set in the conda environment. There is a dedicated pip section in `env/environment.yaml` . For instance, adding APPLES required:

```
name: PEWO
channels:
  - bioconda
dependencies:
  - pip :
     - apples
```

* **Path to your binary**

Before reaching the step of a published software, you are likely to set harcoded paths to your binary. Before launching a PEWO workflow, load the PEWO environement, then add the path to your binary in PATH.

```
conda activate PEWO
export PATH=$PATH:/path/to/binary
```

## Construction of new workflows