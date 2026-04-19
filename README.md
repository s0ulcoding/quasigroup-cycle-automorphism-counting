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
*(Table is available in the "program output")*

## Build & Run
To compile the project with MPI support:
mpic++ -O3 src/*.cpp -o quasigroup_count
mpirun -np 8 ./quasigroup_count

##References
Titov G.N., Galstyan A.K. Recitation of the finite order quasigroups with a cycle automorphism. BJIST, Volume 2, Issue 2, April 2017.

Wanless I.M. Diagonally cyclic latin squares. J. Combin. Des. 2004.
