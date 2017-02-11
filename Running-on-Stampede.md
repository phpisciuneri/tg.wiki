This page provides instructions for getting the TG code up and running on Stampede.

In general, please familiarize and rely on the [Stampede User Guide](https://portal.xsede.org/tacc-stampede) for system documentation.  I tried to list relevant sections of the documentation in the instructions below.

## Logging In

- Create or log in with your TACC account [here](https://portal.tacc.utexas.edu/).
- You will need to pair your account with a mobile app using the TACC Token App.  This replaces the RSA keys that they used to issue. See the instructions [here](https://portal.tacc.utexas.edu/tutorials/multifactor-authentication).
- Log in: `$ ssh <user>@stampede.tacc.xsede.org` and enter the token provided by the TACC Token App when prompted for `TACC Token Code: `.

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

**You will need to log out and log back in for the changes to your environment to be picked up.** Please do so before the next step.

## Building Code

- Check out the code and all dependencies.  **Please note that due to the dependency on Chemkin we are still checking out the code from the Pitt SVN repositories.**

  ```bash
  ~$ svn co --username <pittID> https://collab.sam.pitt.edu/svn/iplmcfd/branches/tg tg

  # verify that everything is there
  ~$ ls tg
  build-frank.sh  build-stampede.sh  doc  post        site-macros  test
  build-mpi.sh    CMakeLists.txt     ext  README.txt  src

  # verify that all external dependencies were pulled down
  ~$ ls tg/ext
  chemkinpp  metis  paragon  tvmet
  ``` 

- Configure and build:

  ```bash
  # configure
  $ cd tg
  ~/tg$ . build-stampede.sh

  # build
  ~/tg/build$ make -j4
  ```

  **You may see multiple warnings and remarks during these stages, but should not encounter any errors.**

## Job Script

Place the following inside a file called `tg.job` directly under your `$HOME` directory:

```bash
#!/bin/bash                                                                                  
#SBATCH -A TG-ASC160085   # the allocation to charge SUs                                                                      
#SBATCH -J tg                                                                                
#SBATCH -o tg.o%j                                                                            
#SBATCH -n 64             # number of cores                                                  
#SBATCH -p development    # normal, development - Use development queue for test runs                                             
#SBATCH -t 00:20:00       # hh:mm:ss                                                         

cd $SCRATCH               # it is good practice to never have I/O from running jobs write to $HOME

## copy necessary files to scratch
mkdir -p tg
cd tg

cp $HOME/tg/build/tg .
cp $HOME/tg/build/*.dat	.
cp $HOME/tg/build/simparam.in .

## launch the program                                                                        
ibrun tacc_affinity ./tg simparam.in
```

- More information about the types and limits associated with each queue is available [here](https://portal.xsede.org/tacc-stampede#running-slurm-queue).

- More specific information about launching MPI applications is available [here](https://portal.xsede.org/tacc-stampede#launchingmpi).

- `tacc_affinity` is specified as Stampede's analog of *binding to core*.  See [here](https://portal.xsede.org/tacc-stampede#running-affinity) for more information.

## Running

- Submit the job using `sbatch`:

  ```bash
  ~$ sbatch tg.job
  ...
  Submitted batch job 8247806
  ```

- Check on job status with `showq`:

  ```bash
  ~$ showq -u <userid>
  SUMMARY OF JOBS FOR USER: <userid>

  ACTIVE JOBS--------------------
  JOBID     JOBNAME    USERNAME      STATE   CORE   REMAINING  STARTTIME
  ================================================================================
  8247806   tg         <userid>      Running 64       0:16:21  Fri Feb 10 21:53:34

  WAITING JOBS------------------------
  JOBID     JOBNAME    USERNAME      STATE   CORE     WCLIMIT  QUEUETIME
  ================================================================================

  Total Jobs: 1     Active Jobs: 1     Idle Jobs: 0     Blocked Jobs: 0  
  ```

- Once the job begins running stdout is redirected to an output file in your $HOME directory:

  ```bash
  ~$ cat tg.o8247806
  TACC: Starting up job 8247806
  TACC: Setting up parallel environment for MVAPICH2+mpispawn.
  TACC: Starting parallel tasks...
  Zoltan, version: 3.82

  0%   10   20   30   40   50   60   70   80   90   100%
  |----|----|----|----|----|----|----|----|----|----|
  ****
  ``` 


