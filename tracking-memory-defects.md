Explanations and instructions on how to track common memory defects in MueLu

# Using clang tools
`clang` and `llvm` provide comprehensive tools to analyze the quality of code from formatting tools to compiler assisted debugging to just-in-time code optimization.
One such tools is the address sanitizer library that can be linked against at compilation time to keep track of memory leaks, uninitialized memory, out-of-bound access...

## Requirements
Of course you need a clang compiler to use the clang address sanitizer, at the time of writing `clang/7.0.1` is used through the sems modules.

# Using valgrind