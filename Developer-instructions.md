# Developer intructions

## PEWO package directories

PEWO is based on python 3 and mixes a) python packages, b) snakemake rules and 3) diverse R and java accessory scripts, mainly related to visualisation.

Its code is organized as follows:

```
./PEWO_workflow
  |_ demos              pre-configured demonstration workflows, used in tutorials
  |_ envs               conda environment definitions
  |_ modules            snakemake rules
  |_ pewo               pure python sub-packages developed for PEWO
  |  |_ alignment       alignment functions
  |  |_ io              input files functions
  |  |_ likelihood      likelihood procedure functions
  |_ scripts            non-python scripts (ultimately, will be rewritten as python packages)
  |  |_ R               R scripts, currently used to plot results
  |  |_ java            java functions, currently used in some tree manipulation operations
  |_ dataset            benchmark datasets (aggregated from pplacer, epa-ng or rappas papers)
```

## Contribution rules:

* Python 3 is the coding language of PEWO and new functionnalities coded in PEWO should be implemented as novel snakemake rules in `modules/`  and novel python 3 packages in `pewo/`.

* The `script/` diretory is intended to rapidly import existing piece of code that were initally written in different languages. For instance, tree pruning functions were initially coded in java (repository [PEWO_java](https://github.com/blinard-BIOINFO/PEWO_java) and are currently compiled and installed in `scripts/java/`. But 
 over time, these functions will probably be rewritten in pure python and moved to a `pewo/pruning/` python package.

* Use the conda and pip package managers to add new dependencies in PEWO. These repositories are becoming a standard in many application where reproducibility is key. Any useful bioinformatic tool will rapidly end-up there.

* Rules based on binaries or sources requiring Python 2 can be used in PEWO. To do so, the corresponding snakemake rules can be associated to conda environements definitions based on python 2 (see [snakemake integrated package management](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html). The code of the rule itself has to be python 3, only the execution of the rule will be in the context of a python 2 environement. The user should then add the corresponding environment files in `envs/`. 

* PEWO is not intended to be a dataset repository, the demos/ and datasets/ directories are these mostly for demonstration purposes and sharing some of the datasets used in our manuscripts. However, if you build new workflows targetting new phylogennetic placement applications of even new demos for those appplciations, you are welcome to add new datasets (PEWO contains mostly examples related to taxonomic markers and short viral genomes).

*


## Adding your own placement software in PEWO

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