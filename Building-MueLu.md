# TPLs requirements (as of January 2019)
Trilinos requires c++11 to be available so an appropriate compiler must be selected, compatible Blas and Lapack libraries are also required.

Although not strictly necessary, it is very common to compile Trilinos/MueLu using an mpi library to perform parallel computations.

> Note: if you are at Sandia, you can look into sems modules to get the required compiler/blas/lapack/mpi libraries

# CMake configuration
General option to configure CMake within Trilinos are provided in the trilinos (wiki)[https://github.com/trilinos/Trilinos/wiki/Tools-%7C--CMake]
The MueLu specific options that one wants to use to configure CMake are the following:

```
-D Trilinos_ENABLE_MueLu=ON \
-D   MueLu_ENABLE_TESTS=ON \
-D   MueLu_ENABLE_EXAMPLES=ON \
-D   MueLu_ENABLE_Experimental=ON \
-D   MueLu_ENABLE_Kokkos_Refactor=ON \
-D   MueLu_ENABLE_Kokkos_Refactor_Use_By_Default=ON \
```

# Actual build and install