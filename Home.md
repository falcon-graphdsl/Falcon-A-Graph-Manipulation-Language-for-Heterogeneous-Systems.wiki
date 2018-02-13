Welcome to the Falcon-A-Graph-Manipulation-Language-for-Heterogeneous-Systems wiki!
Welcome to the A-Heterogeneous-DSL-for-CPU-and-GPU wiki! This work is part of the ACM TACO publication Falcon: A Graph Manipulation Language for Heterogeneous Systems ( http://dl.acm.org/citation.cfm?id=2842618).

Above code can be used freely for any academic research works. If you are using the code please cite the above paper.

Graph algorithms have been shown to possess enough parallelism to keep several computing resources busy – even hundreds
of cores on a GPU. Unfortunately, tuning their implementation for efficient execution on a particular hardware configuration
of heterogeneous systems consisting of multi-core CPUs and GPUs is challenging, time-consuming, and error-prone. To
address these issues, we propose a Domain Specific Language (DSL), Falcon, for implementing graph algorithms that
(i) abstracts the hardware, (ii) provides constructs to write explicitly parallel programs at a higher level, and (iii) can work
with general algorithms that may change the graph structure (morph algorithms). We illustrate the usage of our DSL to
implement local computation algorithms (that do not change the graph structure) and morph algorithms such as Delaunay
mesh refinement, survey propagation and dynamic SSSP on GPU and multi-core CPU. Using a set of benchmark graphs, we
illustrate that the generated code performs close to the state-of-the-art hand-tuned implementations.

Other Publications based on Falcon

DH-Falcon: A Language for Large-Scale Graph Processing on Distributed Heterogeneous Systems. IEEE cluster 2017.

http://ieeexplore.ieee.org/document/8048957/

Large Scale Graph Processing in a Distributed Environment.  Euro-Par 2017: Parallel Processing Workshops-2017.

https://link.springer.com/chapter/10.1007/978-3-319-75178-8_38.



