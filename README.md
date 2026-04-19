# Counting Quasigroups with a Cycle Automorphism

This project provides an optimized high-performance tool for calculating the number of quasigroups (Latin squares) of order $n$ that possess a cycle automorphism of length $k$. 

The theoretical framework is based on the research by **G.N. Titov and A.K. Galstyan (2017)**: *"Recitation of the finite order quasigroups with a cycle automorphism"*.

## Key Features
- **Theoretical Basis**: Implementation of counting formulas based on partial orthomorphisms.
- **Performance**: 
  - **Bitmask Optimization**: Fast Latin square property checks.
  - **Pruning**: Efficient backtracking with branch cutting.
  - **MPI Parallelization**: Support for distributed computing on clusters.
  - **BigInt**: Custom arbitrary-precision arithmetic to handle numbers exceeding $10^{40}$.

## Results
The algorithm has successfully computed values up to $n=18, k=18$. Some of these results are being contributed to the OEIS.

================================================================================
    n    k                                           l(n, k)       Time (s)
--------------------------------------------------------------------------------
    4    2                                                16          0.000
    4    3                                                 9          0.000
    4    4                                                 0          0.000
    5    2                                                 0          0.000
    5    3                                               144          0.000
    5    4                                                32          0.000
    5    5                                                15          0.000
    6    2                                                 0          0.000
    6    3                                              2592          0.000
    6    4                                               768          0.000
    6    5                                                75          0.000
    6    6                                                 0          0.000
    7    2                                                 0          0.000
    7    3                                                 0          0.000
    7    4                                             41472          0.000
    7    5                                              4000          0.000
    7    6                                               288          0.000
    7    7                                               133          0.000
    8    2                                                 0          0.000
    8    3                                                 0          0.000
    8    4                                           7962624          0.000
    8    5                                            388800          0.000
    8    6                                             19584          0.000
    8    7                                               931          0.000
    8    8                                                 0          0.000
*(Full table is available in the "program output")*

## Build & Run
To compile the project with MPI support:
mpic++ -O3 src/*.cpp -o quasigroup_count
mpirun -np 8 ./quasigroup_count

##References
Titov G.N., Galstyan A.K. Recitation of the finite order quasigroups with a cycle automorphism. BJIST, Volume 2, Issue 2, April 2017.

Wanless I.M. Diagonally cyclic latin squares. J. Combin. Des. 2004.
