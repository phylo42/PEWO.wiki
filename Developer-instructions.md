# Developer intructions

## PEWO package directories

PEWO mixes : 
a) python packages
b) snakemake rules 
c) some accessory scripts in other languages

All these components are to placed in specific directories. 
Directories important to the addition of a new placement software are hilighted by * .

Current PEWO source tree:

```
./PEWO_workflow
  |
  |_ demos              pre-configured demonstration workflows, used in tutorials
  |
  |_ envs               conda environment definitions
  |
  |_ modules            snakemake rules
  |  |_alignment        rules calling alignment software
  |  |_op               rules of other operations (pruning, stats, plots...)
  |  |_placement     *  rules calling placement softwares
  |  |_utils         *  rules input/output building functions
  |
  |_ pewo            *  pure python sub-packages developed for PEWO
  |  |_ alignment       alignment functions
  |  |_ io              input files functions
  |  |_ likelihood      likelihood procedure functions
  |
  |_ scripts            non-python scripts used in PEWO
  |  |_ R               R scripts, (results plots)
  |  |_ java            java sources, (tree manipulation)
  |
  |_ dataset            benchmark datasets (aggregated from placement papers)
```

## Contribution rules:

* New PEWO functionalities are to be coded in **python 3**.

* **snakemake rules** will be placed in `modules/`  and **python 3 packages** in `pewo/`.

* The **`script/` diretory** is intended to rapidly import existing **piece of code that were initally written in different languages**. For instance, tree pruning functions were initially coded in java (repository [PEWO_java](https://github.com/blinard-BIOINFO/PEWO_java) and are currently compiled and installed in `scripts/java/`. But **with time**, these functions will ultimately be **rewritten in pure python** and moved to a `pewo/`.

* Adding **new dependancies** in PEWO is done via **conda and pip package managers**. These repositories are becoming a standard in many application where reproducibility is key. Any useful bioinformatic tool will rapidly end-up there.

* Rules based on binaries or sources requiring **Python 2 can be executed in PEWO**. To do so, do not write any python 2 code, but used python 2 based environments in the corresponding snakemake rules (see [snakemake integrated package management](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html). The corresponding environment definitions will be stored in `envs/`. 

* **PEWO is not intended to be a dataset repository**, the demos/ and datasets/ directories are these mostly for demonstration purposes and sharing some of the datasets used in our manuscripts. However, if you build new workflows targetting new phylogennetic placement applications of even new demos for those appplciations, you are welcome to add new datasets (PEWO contains mostly examples related to taxonomic markers and short viral genomes).


## Using your own placement software in PEWO

### 1) PEWO environment extension

** Early development stages **

Before reaching the step of a published software, you are likely to use harcoded paths to your binary. Before launching PEWO workflow, load the PEWO environement, then add the path to your binary in PATH. For instance, APPLES main script can be targeted with:

```
conda activate PEWO
export PATH=$PATH:/path/to/run_apples.py
```

** Via software repositories **

Some of the purpose of PEWO are to facilitate benchmarking with different genetic markers or test the latest phylogenetic placement solutions. Using PEWO and software repository combination will remove the hurdle of setuping different software prior to the anlyses themselves. 

PEWO dependancies are controlled via conda and pip, with several advantages:
* once set via a conda environment, future users will not need to care about the installation of the phylogenetic placement software, it be automated at PEWO installation.
* by default, always the most up-to-date version will be installed in PEWO.
* at the opposite, you can manually set a specific phylogenetic placement software version.

**Conda example**

If your software is available on a conda channel, just add the corresponding channel and the package name to the PEWO environment definition, which is located in `env/environement.yaml` . For instance, adding RAPPAS required to add the following lines (APPLES is currently not available on any conda channel):

```
name: PEWO
channels:
  - bioconda
  - [...]
dependencies:
  - rappas
  - [...]
```

**pip example**

APPLES can be installed as a _pip_ package. Conda allows pip environment encapsulation, so the package will be indirectly installed in the conda environment. For instance, adding APPLES requires:

```
name: PEWO
channels:
  - [...]
dependencies:
  - [...]
  - pip :
     - apples
     - [...]
```

### 2) PEWO vocabulary extension

Software name, software parameters names and directory names are controlled troughout PEWO sources. Before building a snakemake rule for your placement software, you need to determine several names that:

* follow the naming convention described in the table below
* are not already reserved for other placement software already supported in PEWO

After addition to PEWO, these names will be reserved, used troughout the workflows and associated to your software.

| category | rules | regexp | allowed | forbidden | already reserved in PEWO |
|---|---|---|---|---|---|
| software | lowercase, not numerical, no special characters  | [a-z]+ | mysoft | my_soft, Mysoft, mysoft1, my-soft, ... | epa, epang, pplacer, rappas, apples |
| software parameter | lowercase,not numerical,no special characters | [a-z]+ | size, wx, l, p, set, ... | Size, w1, l-p, p-34, ... | g, h, bigg, ms, sb, mp, k, o, red, ar, m, c |

Note that only software parameters having an influence on placement results deserves to be reserved. Parameters related for instance to verbosity, output/input formats, threads... have no influcence and are parameters combinations that should not be tested in PEWO workflows.

**Some examples:**

* **EPA:** An alignment-based method. While the alignment method will influence the placement, let's focus on the placement itself.

The -g command-line matters define the proportion of branch that will be optimized, this influcences placement results. We reserved the names "epa" and the parameter "g".

* **EPA-ng:** An alignment-based method. While the alignment method will influence the placement, let's focus on the placement itself.

It offers 4 modes to accelerate placement via different heuristics. We reserved the name "epang" and the parameter "h" (heuristic). Then: 

- heuristic 1 is a reimplementation of EPA approach, controlled by command line option -g . As this parameter is exactly the same as in EPA, we do not need to reserve a novel parameter name. "g" is already reserved.
- heuristic 2 is a novel, faster alternative, search depth being controlled by option -G . We reserve parameter name "bigg" (read "big G").
- heuristic 3 is a reimplementation of pplacer approach, however its parameters cannot be tuned via command-line. No parameter name to reserve.
- heuristic 4 is, in fact, "no heuristics" (heuristics deactivated. No parameter name to reserve.

attributing a parameter defining the heuristic will allow to test the influence of -g and -G parameters values (in heuristics 1 and 2 respectively), but also to produces statistics comparing EPA-ng to itself, in its different heuristics. 

* **RAPPAS:** An alignment-free, phylo-kmer base method, working in two phases: database (DB) construction and placement itself. We reserve the name "rappas", then several steps have an influence on placements.

* reference alignment columns filtering (impacts k-mer based approaches): options --reduction of its command-line. We reserved the parameter "red".
* which software is used for ancestral reconstruction (rappas supports Phyml, PAML & RAxML-ng): option -b in its command-line, but to be more explicit we reserved the parameter name "ar".
* parameters related to phylo-kmer database itself: options -k and -o . We reserved the parameters "k" and "o".

**At the end**, we reserved the following set of software name | parameter names:

* epa | g
* epang | h, g, bigg
* rappas | red, ar, k, o


### 3) Placement Snakemake rule 


### 4) Optional: visualisation 


# Construction of new workflows