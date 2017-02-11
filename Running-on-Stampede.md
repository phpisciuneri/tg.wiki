This page provides instructions for getting the TG code up and running on Stampede.

## Logging In

- Create or log in with your TACC account [here](https://portal.tacc.utexas.edu/).
- You will need to pair your account with a mobile app using the TACC Token App.  This replaces the RSA keys that they used to issue. See the instructions [here](https://portal.tacc.utexas.edu/tutorials/multifactor-authentication).
- Log in: `ssh <user>@stampede.tacc.xsede.org` and enter the `TACC Token Code: ` using the TACC Token App when prompted.

## Setting Up Environment

In order to build the TG code on the edge nodes and run the code on the compute nodes we need to set our environment accordingly.  This is all done within your `$HOME/.bashrc`.

- Under `SECTION 1` load the following modules:

  ```bash
  ##################################################################
  # **** PLACE MODULE COMMANDS HERE and ONLY HERE.              ****
  ##################################################################

  module load boost
  module load trilinos
  module load cmake
  module load valgrind
  ```

  This will load the default versions of boost, trilinos (for Zoltan), cmake and valgrind (if you want to use it).

- Under `SECTION 2` export the following environment variables:

  ```bash
    ###################################################################
  # **** PLACE Environment Variables including PATH here.        ****
  ###################################################################
  
  # boost
  export BOOST_ROOT=$TACC_BOOST_DIR
  export BOOST_INCLUDE_DIR=$TACC_BOOST_INC

  # zoltan
  export ZOLTAN_ROOT=$TACC_TRILINOS_DIR
  export LD_LIBRARY_PATH=$ZOLTAN_ROOT/lib:$LD_LIBRARY_PATH
  export CMAKE_PREFIX_PATH=$TACC_TRILINOS_DIR/lib/cmake:$CMAKE_PREFIX_PATH
  ```

  This will help cmake to automatically pick up the required dependencies during configuration.

## Building Code

## Job Script

## Running
