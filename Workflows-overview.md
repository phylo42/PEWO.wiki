
PEWO compiles a set of worflows dedicated to the evaluation of phylogenetic placement algorithms and their software implementation. It focuses on reporting placement accuracy under different conditions and associated computational costs.

It is built on *Snakemake* + *Miniconda3* and rely extensively on the *Bioconda* and *Conda-forge* repositories, making it portable to most OS supporting Python 3. A specific phylogenetic placement software can be evaluated by PEWO as long as it can be installed on said OS via conda.

# Accuracy workflow (AC)

It uses 2 metrics: 
* *Node Distance (ND* : A topological ditance, which evaluate placement accuracy by measuring, for each query sequence, the number of nodes seperating the branch acssociated to the __expected__ placement and the __observed__ placement 
* *Expected Node Distance (eND)* : An improved version of ND, which takes into account placement weights (e.g. Likelihood Weight Ratios, see documentation).

This standard procedure was introduced with EPA and reused in PPlacer and RAPPAS original manuscripts. The reference tree is pruned randomly. For each pruning, the __expected__ placement is the branch from wich the subtree was pruned. Pruned leaves are placed on the pruned tree, resulting to a set of __observed__ placements from which ND and eND can be computed.

# Likelihood Improvement workflow (LI)
 
Rapid evaluation of phylogenetic placements designed for developers and rapid evaluation of small changes in the code/algorithms. Following placement, a reoptimisation simply highlights better of worse results, in terms of likelihood changes.

# Ressources workflow (RES)
CPU and peek RAM consumption are measured for every steps required to operate a pylogenetic placement (including alignment in alignment-based methods and ancestral state reconstruction + database build in alignment-free methods). This procedure mostly intend to evaluate the scalability of the methods, as punctual analyses or routine placement of large sequence volumes do not induce the same constraints. 