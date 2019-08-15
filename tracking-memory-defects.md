Explanations and instructions on how to track common memory defects in MueLu

# Using clang tools
`clang` and `llvm` provide comprehensive tools to analyze the quality of code from formatting tools to compiler assisted debugging to just-in-time code optimization.
One such tools is the address sanitizer library that can be linked against at compilation time to keep track of memory leaks, uninitialized memory, out-of-bound access...

## Requirements
Of course you need a clang compiler to use the clang address sanitizer, at the time of writing `clang/7.0.1` is used through the sems modules. Below is a minimal configuration script that enables the sanitizer at build and link time.

```
	echo "Configure sanitized version of Trilinos to identify memory issues"
	cd ${TRILINOS_BUILD_ROOT}/sanitizer
        rm -f CMakeCache.txt
        rm -rf CMakeFiles
	cmake \
            -G "Ninja" \
	    -D CMAKE_BUILD_TYPE:STRING="DEBUG" \
	    -D BUILD_SHARED_LIBS=ON \
            -D CMAKE_LINKER:FILEPATH=${SEMS_CLANG_ROOT}/bin/clang++ \
            -D CMAKE_EXE_LINKER_FLAGS:STRING="-fsanitize=address" \
            -D CMAKE_CXX_FLAGS="${CXX_WARNINGS_CLANG}" \
	    -D Trilinos_ENABLE_CXX11=ON \
            -D Trilinos_ENABLE_Fortran=OFF \
	    -D TPL_ENABLE_MPI=ON \
	    -D Trilinos_ENABLE_OpenMP=ON \
            -D Trilinos_ENABLE_FLOAT=OFF \
            -D Trilinos_ENABLE_COMPLEX_DOUBLE=OFF \
	    -D Trilinos_ENABLE_EXPLICIT_INSTANTIATION=ON \
            -D Teuchos_GLOBALLY_REDUCE_UNITTEST_RESULTS=ON \
	    -D Trilinos_ENABLE_Amesos2=ON \
	    -D Trilinos_ENABLE_Belos=ON \
            -D   Belos_ENABLE_TESTS=OFF \
	    -D Trilinos_ENABLE_Epetra=ON \
            -D   Epetra_ENABLE_TESTS=OFF \
	    -D Trilinos_ENABLE_EpetraExt=ON \
	    -D Trilinos_ENABLE_Galeri=ON \
	    -D Trilinos_ENABLE_Ifpack2=ON \
            -D   Ifpack2_ENABLE_TESTS=OFF \
            -D   Ifpack2_ENABLE_EXAMPLES=OFF \
            -D Trilinos_ENABLE_KokkosKernels=ON \
            -D  KokkosKernels_ENABLE_TESTS=OFF \
	    -D Trilinos_ENABLE_MueLu=ON \
	    -D   MueLu_ENABLE_TESTS=ON \
	    -D   MueLu_ENABLE_EXAMPLES=ON \
            -D   MueLu_ENABLE_Experimental=ON \
            -D   MueLu_ENABLE_Kokkos_Refactor=ON \
            -D   MueLu_ENABLE_Kokkos_Refactor_Use_By_Default=ON \
            -D   MueLu_CXX_FLAGS="${CXX_WARNINGS_CLANG}" \
            -D Trilinos_ENABLE_Pamgen=ON \
            -D   Pamgen_ENABLE_TESTS=OFF \
	    -D Trilinos_ENABLE_Tpetra=ON \
            -D   Tpetra_ENABLE_TESTS=OFF \
            -D Trilinos_ENABLE_TrilinosCouplings=ON \
            -D   TrilinosCouplings_ENABLE_EXAMPLES=ON \
            -D Trilinos_ENABLE_Xpetra=ON \
            -D   Xpetra_ENABLE_TESTS=ON \
            -D   Xpetra_ENABLE_Experimental=ON \
            -D   Xpetra_ENABLE_Kokkos_Refactor=ON \
	    -D Trilinos_ENABLE_Zoltan=ON \
	    -D Trilinos_ENABLE_Zoltan2=ON \
            -D Trilinos_ENABLE_STK=OFF \
	    -D CMAKE_INSTALL_PREFIX:PATH=${TRILINOS_BUILD_ROOT}/sanitizer \
	    ${TRILINOS_SOURCE} 2>&1 | tee ${TRILINOS_BUILD_ROOT}/sanitizer/configure_sanitizer.log
```

# Using valgrind