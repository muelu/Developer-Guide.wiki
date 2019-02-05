# TPLs requirements (as of January 2019)
Trilinos requires c++11 to be available so an appropriate compiler must be selected, compatible Blas and Lapack libraries are also required.

Although not strictly necessary, it is very common to compile Trilinos/MueLu using an mpi library to perform parallel computations.

> Note: if you are at Sandia, you can look into sems modules to get the required compiler/blas/lapack/mpi libraries

# CMake configuration

# Actual build and install