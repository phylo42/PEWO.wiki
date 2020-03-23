
PEWO compiles a set of worflows dedicated to the evaluation of phylogenetic placement algorithms and their software implementation. It focuses on reporting placement accuracy under different conditions and associated computational costs.

It is built on *Snakemake* + *Miniconda3* and rely extensively on the *Bioconda* and *Conda-forge* repositories, making it portable to most OS supporting Python 3. A specific phylogenetic placement software can be evaluated by PEWO as long as it can be installed on said OS via conda.

# Accuracy workflow (AC)

This standard procedure was introduced with EPA (Berger et al, 2010) and reused in PPlacer and RAPPAS original manuscripts (Matsen et al, 2011 ; Linard et al, 2019). 

It aims to measure 2 topological metrics: 
* **Node Distance (ND)** : evaluates placement accuracy by measuring, for each query sequence, the number of reference tree nodes separating the branch associated to the _expected_ placement and the _observed_ placement. 
* **expected Node Distance (eND)** : An improved version of ND, which takes into account placement weights (e.g. Likelihood Weight Ratios, found in jplace files).

Briefly, in each pruning the reference tree is pruned by random selection of an internal node and removal of the corresponding subtree. Pruned leaves are used as query sequences, and it is expected that they place on the pruned branch where was initially attached the pruned subtree. For each query, the _expected_ placement is this latter branch and the _observed_ placement is the actual placement. From these 2 branches ND and eND can be computed.

Below is a detailed example of the Snakemake workflow that is generated in [tutorials, example 2](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation#example2). To display a smaller graph, the analysis is restricted to 2 prunings and default software parameters (such graph can be reproduced using the --dag option of Sankemake).

<p align="center">
<img src="https://github.com/phylo42/PEWO/wiki/images/accuracy_2pruning.svg" />
</p>

These operations can be grouped into 4 categories:

* **Prunings :** The pruning themselves.
* **Placements :** Various operations necessary to the placement of pruned leaves to the pruned trees, including pre-placement requirements (query to reference alignments, phylo-kmer database build...). Subgraph structures related to the tested software are hilighted in red. For instance, here alignment-based methods have in common alignment-related operations. Each block of placement operations is repeated for each pruning (in blue).
* **Metrics :** Metric computations based on the jplace outputs of the different software for the different tested parameters. Produces output tsv tables outputs (see [tutorials](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation)).
* **Plots :** Dynamic plot generation. Produces svg output images (see [tutorials](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation)).

<p align="center">
<img src="https://github.com/phylo42/PEWO/wiki/images/accuracy_2pruning_annotated.svg" />
</p>

# Likelihood Improvement workflow (LI)
 
This procedure was developped for PEWO and proposes a rapid evaluation of phylogenetic placements. It is mostly designed for developers and rapid evaluation of small changes in the code/algorithms. Following placement, a reoptimisation simply highlights better of worse results, in terms of likelihood changes.

Briefly, a set of query reads can be placed. For each placement (each query), the resulting jplace is read and a new tree aggregating reference tree + query is built and reoptimized under the same model of evolution. Likelihood gain or loss are then reported.

Below is a detailed example of the Snakemake workflow that is generated in [tutorials, example 6](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation#example6). To display a smaller graph, the analysis is restricted to a single query (such graph can be reproduced using the --dag option of Sankemake).

<p align="center">
<img width="70%" src="https://github.com/phylo42/PEWO/wiki/images/likelihood.svg" />
</p>

Operations can be grouped into 4 categories:

* **Placements :** Various operations necessary to the placement of pruned leaves to the pruned trees, including pre-placement requirements (query to reference alignments, phylo-kmer database build...). Subgraph structures related to the tested software are hilighted in red. For instance, here alignment-based methods have in common alignment-related operations. Each block of placement operations is repeated for each pruning (in blue).
* **Likelihood computations :** Tree aggreagations and reoptimisations. Produces output tsv tables outputs (see [tutorials](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation)).
* **Plots :** Dynamic plot generation. Produces svg output images (see [tutorials](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation)).

<p align="center">
<img width="70%" src="https://github.com/phylo42/PEWO/wiki/images/likelihood_annotated.svg" />
</p>

# Ressources workflow (RES)

CPU and peek RAM consumption are measured for operations that are compulsory to pylogenetic placement, which includes alignment in alignment-based methods and ancestral state reconstruction + database build in alignment-free methods. This procedure mostly intend to evaluate the scalability of the methods, as punctual analyses or routine placement of large sequence volumes do not induce the same constraints. Resource consumption is measured via the *benchmark* tools integrated in Snakemake.

Below is a detailed example of the Snakemake workflow that is generated in [tutorials, example 5](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation#example5). To display a smaller graph, the analysis is restricted to only 2 parameter combinations for each tested software (such graph can be reproduced using the --dag option of Sankemake).

<p align="center">
<img src="https://github.com/phylo42/PEWO/wiki/images/resource.svg" />
</p>

Operations can be grouped into 4 categories:

* **Placements :** Various operations necessary to the placement of pruned leaves to the pruned trees, including pre-placement requirements (query to reference alignments, phylo-kmer database build...). Subgraph structures related to the tested software are hilighted in red. For instance, here alignment-based methods have in common alignment-related operations. Each block of placement operations is repeated for each pruning (in blue).
* **Plots & metrics :** Produces output tsv tables outputs using Sakemake benhcmark tools and dynamically generate plots from the results (see [tutorials](https://github.com/phylo42/PEWO/wiki/Tutorials-and-results-interpretation)).

Plots focuses on the successive operations necessary to placements, which are different in alignment-based and alignment-free methods and how this difference impacts resources necessary to the analysis of a few samples or many samples on a daily basis. More precisely, the plot times for 1000 samples are computed as follows :

* **RAPPAS (alignment-free) :** 1 ancestral reconstruction (ansrec) + 1 database build (rappas-dbbuild) + 1000 placements (rappas-placement)
* **alignment-based methods :** 1000 alignments (hmmalign) + 1000 placements (epa, epang, pplacer or apples)

<p align="center">
<img src="https://github.com/phylo42/PEWO/wiki/images/resource_annotated.svg" />
</p>