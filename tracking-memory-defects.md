Explanations and instructions on how to track common memory defects in MueLu

# Using clang tools
`clang` and `llvm` provide comprehensive tools to analyze the quality of code from formatting tools to compiler assisted debugging to just-in-time code optimization.
One such tools is the address sanitizer library that can be linked against at compilation time to keep track of memory leaks, uninitialized memory, out-of-bound access...

## Requirements
Of course you need a clang compiler to use the clang address sanitizer, at the time of writing `clang/7.0.1` is used through the sems modules. See below a list of modules loaded to perform the build.

```
[lberge@trappist muelu]$ module list
Currently Loaded Modulefiles:
  1) sems-env                   3) sems-clang/7.0.1           5) sems-cmake/3.12.2
  2) sems-gcc/5.3.0             4) sems-openmpi/1.10.1        6) sems-ninja_fortran/1.8.2
```

You also need to tell clang to instrument the code and to link against the sanitizer library. Below is a minimal configuration script that enables the sanitizer at build and link time.

```
CXX_WARNINGS_CLANG="-Wall -Wno-vla -Wno-pragmas -Wno-unknown-pragmas -Wno-unused-local-typedefs -Wno-deprecated-declarations -Wno-address -Wno-inline -DTRILINOS_HIDE_DEPRECATED_HEADER_WARNINGS -fsanitize=address -fno-omit-frame-pointer"

echo "Configure sanitized version of Trilinos to identify memory issues"
cd ${TRILINOS_BUILD_ROOT}/sanitizer
rm -f CMakeCache.txt
rm -rf CMakeFiles
cmake \
  -G "Ninja" \
  -D CMAKE_BUILD_TYPE:STRING="DEBUG" \
  -D BUILD_SHARED_LIBS=ON \
  -D CMAKE_LINKER:FILEPATH=${SEMS_CLANG_ROOT}/bin/clang++ \      <---- you need to specify the clang linker!
  -D CMAKE_EXE_LINKER_FLAGS:STRING="-fsanitize=address" \        <---- the sanitizer flag is also needed by the linker
  -D CMAKE_CXX_FLAGS="${CXX_WARNINGS_CLANG}" \                   <---- defined above and contains flag for sanitizer
  -D Trilinos_ENABLE_CXX11=ON \
  -D Trilinos_ENABLE_Fortran=OFF \
  -D TPL_ENABLE_MPI=ON \
  -D Trilinos_ENABLE_OpenMP=ON \
  -D Trilinos_ENABLE_FLOAT=OFF \
  -D Trilinos_ENABLE_COMPLEX_DOUBLE=OFF \
  -D Trilinos_ENABLE_EXPLICIT_INSTANTIATION=ON \
  -D Teuchos_GLOBALLY_REDUCE_UNITTEST_RESULTS=ON \
  -D Trilinos_ENABLE_MueLu=ON \
  -D   MueLu_ENABLE_TESTS=ON \
  -D   MueLu_ENABLE_EXAMPLES=ON \
  -D   MueLu_ENABLE_Experimental=ON \
  -D   MueLu_ENABLE_Kokkos_Refactor=ON \
  -D   MueLu_ENABLE_Kokkos_Refactor_Use_By_Default=ON \
  -D   MueLu_CXX_FLAGS="${CXX_WARNINGS_CLANG}" \                 <---- this is somewhat redundant but allows to set flag such as -Werror in MueLu only
  -D Trilinos_ENABLE_Xpetra=ON \
  -D   Xpetra_ENABLE_TESTS=ON \
  -D   Xpetra_ENABLE_Experimental=ON \
  -D   Xpetra_ENABLE_Kokkos_Refactor=ON \
  -D CMAKE_INSTALL_PREFIX:PATH=${TRILINOS_BUILD_ROOT}/sanitizer \
  ${TRILINOS_SOURCE} 2>&1 | tee ${TRILINOS_BUILD_ROOT}/sanitizer/configure_sanitizer.log
```

## Example output
Once the build a build of trilinos has been perform, simply running an example will generate a stack trace if a memory misuse is detected. I recommend however to suppress the output from memory issues in mpi and opal in order to get a more readable report. To suppress output from specific libraries you need to set the following environment variable `export LSAN_OPTIONS=suppressions=/path/to/sippression/file/ASAN.supp` and you can find an example of a suppression file below.

```
[lberge@trappist Trilinos_lucbv_builds]$ cat ASAN.supp
leak:libopen-pal
leak:libmpi
```

# Using valgrind