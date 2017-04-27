## When to use the checkin script ##

You must use the checkin script if you are modifying source code, examples or tests.
The checkin script isn't necessary if you're making documentation changes.

## Preparing to run the checkin script ##

### Step 1 ###

Create the directory `CHECKIN`.  This directory can be anywhere.  If you create it in the root of your Trilinos source directory that contains the commits you want to check in, then you must add ```/CHECKIN``` to ```Trilinos/.gitignore```.



### Step 2 ###

Create the file ```CHECKIN/COMMON.config```, which will hold the minimal set of cmake options that are common to all builds, e.g., TPL locations, general cmake options, etc.  The format is one cmake configure option per line. Do not use backslashes as line terminators!

At a minimum, ```COMMON.config``` should contain the following entries:

```
-D BUILD_SHARED_LIBS:BOOL=ON
-D Trilinos_ENABLE_EXPLICIT_INSTANTIATION:BOOL=ON
-D TPL_BLAS_LIBRARIES:PATH=/usr/local/lapack/rhel6/libblas.so
-D TPL_LAPACK_LIBRARIES:PATH=/usr/local/lapack/rhel6/liblapack.so
```

### Step 3 ###

Run the checkin script (you must prepend the path to the script):

```
checkin-test.py --ctest-timeout=600 --do-all -j 16 --push
```

The ```do-all`` option causes a reconfigure/rebuild.  If the builds and tests all pass, the ```--push``` option causes a ```git push``` to the Trilinos repo.

### Extras ###

To disable certain packages

```
checkin-test.py --ctest-timeout=600 --do-all -j 16 --push --disable-packages='Stokhos,TrilinosCouplings'
```

To run the checkin script but use previous results

```
checkin-test.py --enable-packages=Blah --default-builds=MPI_DEBUG --do-all   #builds, runs tests, some fail
checkin-test.py --enable-packages=Blah --default-builds=MPI_DEBUG --push --force-push    #uses results from prior run, pushes
```

To disable certain tests in checkin-script:

```
checkin-test.py --ctest-timeout=600 --st-extra-builds=MPI_SS_DEBUG,SERIAL_SS_RELEASE --do-all -j 16 --push --ctest-options="-E '(Belos_pseudo_ptfqmr_hb_1_MPI_4|Belos_pseudo_ptfqmr_hb_3_MPI_4)'"
```