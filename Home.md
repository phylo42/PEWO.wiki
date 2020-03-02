# PEWO: "Placement Evaluation WOrkflows"
## Contacts
B Linard, N Romashchenko, F Pardi, E Rivals

## Overview
PEWO compiles a set of worflows dedicated to the evaluation of phylogenetic placement algorithms and their software implementation. It focuses on reporting placement accuracy under different conditions and associated computational costs.

It is built on Snakemake + Miniconda3 and rely extensively on the Bioconda and Conda-forge repositories, making it portable to most OS supporting Python 3. A specific phylogenetic placement software can be evaluated by PEWO as long as it can be installed on said OS via conda.

## Main purposes of PEWO :

* Evaluate phylogenetic placement accuracy, given a particular reference species tree (and corresponding reference alignment). For instance, one can run PEWO on different trees built for different taxonomic marker genes and explore which markers produce better placements.

* Given a particular software/algorithm, empirically explore which sets of parameters produces the most accurate placements and for which computational costs. This can be particularly useful when huges volume of sequences are to be placed and one may need to consider a balance between accuracy and scalability (CPU/RAM limitations).

* For developers, provide a basis to standardize phylogenetic placement evaluation and the establishement of benchmarks. PEWO aims to remove the hassle of re-implementing evaluation protocols that were described in anterior studies. In this regards, any phylogenetic placement developper is welcome to pull request new modules in PEWO repository or contact us for future support of their new productions.

## Procedures currently implemented in PEWO :

* **Node Distance (ND)** : This standard procedure was introduced with EPA and reused in PPlacer and RAPPAS original manuscripts. The reference tree is pruned randomly. For each pruning the pruned leaves are placed and accuracy is evaluated as the number of nodes separating expected and observed placements.

* **Expected Node Distance (eND)** : An improved version of ND, which takes into account placement weights (e.g. Likelihood Weight Ratios, see documentation).

* **Likelihood Improvement (LI)** : Rapid evaluation of phylogenetic placements designed for developers and rapid evaluation of small changes in the code/algorithms. Following placement, a reoptimisation simply highlights better of worse results, in terms of likelihood changes.

* **Ressources (RESS)** : CPU and peek RAM consumption are measured for every steps required to operate a pylogenetic placement (including alignment in alignment-based methods and ancestral state reconstruction + database build in alignment-free methods). This procedure mostly intend to evaluate the scalability of the methods, as punctual analyses or routine placement of large sequence volumes do not induce the same constraints.

## Software currently supported by PEWO.

* EPA(RAxML) (Berger et al, 2010)
* PPlacer (Matsen et al, 2011)
* EPA-ng (Barbera et al, 2019)
* RAPPAS (Linard et al, 2019)
* APPLES (Balaban et al, 2019)

Currently, (october 2019) there are no other implementations of phylogenetic placement algorithms. If you implement a new method, you are welcome to contact us for requesting future support or you can directly code a new snakemake module and contribute to PEWO via pull requests (see documentation for contribution rules).