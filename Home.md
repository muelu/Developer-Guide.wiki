Welcome to the Developer-Guide wiki!

# Draft outline of Developer wiki

Github markdown doesn't provide anyway of generating TOC's on individual pages.  There is a browser add-on solution that works pretty well on Firefox, Chrome, and Safari: https://github.com/arthurhammer/github-toc.

## Introduction

* [Introduction to Xpetra](https://github.com/muelu/Developer-Guide/wiki/Introduction-to-Xpetra) [**LBV**]
   
   * Find a jupyter notebook for Xpetra related training [here](https://github.com/tawiesn/docker-images/blob/master/jupyter-cling-centos/xpetra_basics.ipynb). You can download the raw file [here](https://raw.githubusercontent.com/tawiesn/docker-images/master/jupyter-cling-centos/xpetra_basics.ipynb) and run it in your local jupyter installation. The document is released as part of SAND2017-4901 O.

     Alternatively, there is a docker container with all prerequisites preinstalled (Trilinos, jupyter, cling, LaTeX, etc.). [Here](http://www.tawiesn.de/blog/?x=entry:entry170408-231332) you can find all necessary information how to download and use the docker container.

* First steps in MueLu: [**TAW; completed**]
   * There are three jupyter notebook containing a basic introduction into software design and concepts of MueLu
      1) Basics of MueLu::Level: Find it [here](https://github.com/tawiesn/docker-images/blob/master/jupyter-cling-centos/muelu_smoothers.ipynb) or download it from [here](https://raw.githubusercontent.com/tawiesn/docker-images/master/jupyter-cling-centos/muelu_levels.ipynb)
      2) Basics of MueLu level smoothers: Find it [here](https://github.com/tawiesn/docker-images/blob/master/jupyter-cling-centos/muelu_levels.ipynb) or download it from [here](https://raw.githubusercontent.com/tawiesn/docker-images/master/jupyter-cling-centos/muelu_smoothers.ipynb)
      2) Basics of MueLu::Hierarchy: Find it [here](https://github.com/tawiesn/docker-images/blob/master/jupyter-cling-centos/muelu_hierarchy.ipynb) or download it from [here](https://raw.githubusercontent.com/tawiesn/docker-images/master/jupyter-cling-centos/muelu_hierarchy.ipynb)

     These documents are released as part of SAND2017-4901 O.

     Please note: there is a docker container with all prerequisites preinstalled (Trilinos, jupyter, cling, LaTeX, etc.). [Here](http://www.tawiesn.de/blog/?x=entry:entry170408-231332) you can find all necessary information how to download and use the docker container.

* [MueMex: The Matlab Interface to MueLu](https://github.com/muelu/Developer-Guide/wiki/Muemex) [**CMS; Completed**]

## Developer environment

* [Using git](https://github.com/muelu/Developer-Guide/wiki/Using-git) [**JHU**]

* code development
   * [adding new source files / factories](https://github.com/muelu/Developer-Guide/wiki/Adding-new-source-files-or-factories)

* building
   * [SEMS modules](https://github.com/muelu/Developer-Guide/wiki/SEMS-modules)
   * required TPLs
   * cmake configuration
   * external resources
   * how to build on HPC machines [**JHU,CMS**]
      * Hint: The SEMS modules will not help you.


* [debugging](https://github.com/muelu/Developer-Guide/wiki/Debugging)
   * [gdb](https://github.com/muelu/Developer-Guide/wiki/Debugging#debugging-in-serial)
   * [parallel](https://github.com/muelu/Developer-Guide/wiki/Debugging#debugging-in-parallel)

* [Pushing code to the Trilinos repo with the checkin script](https://github.com/muelu/Developer-Guide/wiki/Using-the-checkin-script) [**JHU**]
   * [basic checkin script setup](https://github.com/muelu/Developer-Guide/wiki/Using-the-checkin-script#preparing-to-run-the-checkin-script)
   * [useful options](https://github.com/muelu/Developer-Guide/wiki/Using-the-checkin-script#how-to-setup-separate-development-and-checkin-repositories)
   * [using a remote machine to do the checkin](https://github.com/muelu/Developer-Guide/wiki/Using-the-checkin-script#how-to-setup-separate-development-and-checkin-repositories)
   * [what to do if an unrelated test fails](https://github.com/muelu/Developer-Guide/wiki/Using-the-checkin-script#extras)

## Communication [**JHU**]
 * Mailing lists
     * [Developer lists](https://github.com/muelu/Developer-Guide/wiki/developer-lists)
     * [Nightly testing results](https://github.com/muelu/Developer-Guide/wiki/Nightly-testing)
 * [Github](https://github.com/muelu/Developer-Guide/wiki/using-github)

## Testing
 * [how to write a unit test](https://github.com/muelu/Developer-Guide/wiki/MueLu's-unit-tests) [**LBV**]
 * [Writing a non-unit test](https://github.com/muelu/Developer-Guide/wiki/Writing-a-non-unit-test) 
 * MueLu's cdash dashboard
     * different tracks (nightly, experimental, etc.)
 * how to set up nightly testing on a new machine
     * follow ASCIC machines for naming conventions (Chris will send out an email with details)