Welcome to the Developer-Guide wiki!

# Draft outline of Developer wiki

## Introduction

* Introduction to Xpetra (Luc?)
   * Link to jupyter notebooks

* First steps in MueLu
   * Link to jupyter notebooks

* Muemex - Matlab interface to !MueLu

## Developer environment

* git
    * checking out Trilinos
    * useful git commands
    * external resources

* building
   * SEMS modules
   * required TPLs
   * cmake configuration
   * external resources
   * how to build on HPC machines

* debugging
   * gdb
   * parallel

* Checking in code
   * basic checkin script setup
   * useful options
   * using a remote machine to do the checkin
   * what to do if an unrelated test fails

## Communication
 * Mailing lists
     * dev lists
     * regression lists (including geminga)
 * github issues (e.g., bug reporting)
     * teams

## Testing
 * how to write a unit test
 * MueLu's cdash dashboard
     * different tracks (nightly, experimental, etc.)
 * how to set up nightly testing on a new machine
     * follow ASCIC machines for naming conventions (Chris will send out an email with details)