This is guide to installing Zoltan, part of the Trilionos package, with support for ParMetis on Stampede2.

## Installing Metis

```bash
env=release
srcroot=$HOME/pkg/parmetis-4.0.3/metis
install=$HOME/opt/metis/5.1.0/$env

cd $srcroot
mkdir -p build
cd build

CC=icc CXX=icpc cmake \
    -DCMAKE_BUILD_TYPE=$env \
    -DCMAKE_INSTALL_PREFIX=$install \
    -DGKLIB_PATH=$srcroot/GKlib \
    -DCMAKE_CXX_FLAGS_RELEASE="-O2 -DNDEBUG" \
    -DCMAKE_C_FLAGS_RELEASE="-O2 -DNDEBUG" \
    ..

make 
make install
```

## Install ParMetis

```bash
env=release
srcroot=$HOME/pkg/parmetis-4.0.3
install=$HOME/opt/parmetis/4.0.3/$env

cd $srcroot
mkdir -p build
cd build

CC=mpicc CXX=icpc cmake \
    -DCMAKE_BUILD_TYPE=$env \
    -DCMAKE_INSTALL_PREFIX=$install \
    -DGKLIB_PATH=$srcroot/metis/GKlib \
    -DMETIS_PATH=$srcroot/metis \
    -DCMAKE_CXX_FLAGS_RELEASE="-O2 -DNDEBUG" \
    -DCMAKE_C_FLAGS_RELEASE="-O2 -DNDEBUG" \
    ..

make 
make install
```

**Important Note:** The Zoltan tests (see below) failed for ParMetis when built with `-O3` compiler flags.  Hence the specification of `-O2`.

## Installing Zoltan

```bash
env=release
src=$HOME/pkg/trilinos-12.12.1-Source

cd $src
mkdir -p build
cd build

CC=mpicc CXX=mpicxx FC=mpif90 cmake \
    -DCMAKE_BUILD_TYPE=$env \
    -DCMAKE_INSTALL_PREFIX=$HOME/opt/trilinos/12.12.1/$env \
    -DTPL_ENABLE_MPI:BOOL=ON \
    -DTrilinos_ENABLE_ALL_PACKAGES:BOOL=OFF \
    -DTPL_ENABLE_METIS:BOOL=ON \
    -DTrilinos_ENABLE_Zoltan:BOOL=ON \
    -DZoltan_ENABLE_F90INTERFACE:BOOL=ON \
    -DZoltan_ENABLE_TESTS:BOOL=ON \
    -DZoltan_ENABLE_ParMETIS:BOOL=ON \
    -DMETIS_INCLUDE_DIRS=$HOME/opt/metis/5.1.0/$env/include \
    -DMETIS_LIBRARY_DIRS=$HOME/opt/metis/5.1.0/$env/lib \
    -DParMETIS_INCLUDE_DIRS=$HOME/opt/parmetis/4.0.3/$env/include \
    -DParMETIS_LIBRARY_DIRS=$HOME/opt/parmetis/4.0.3/$env/lib \
    ..

make                                                                                                                               
make install 
```

### Testing Zoltan Install

Zoltan test suite runs multiple MPI processes so we must run the tests in the `development` queue.  Start up a brief interactive session with:

```
$ idev -p development -N 1 -n 8 -t 00:10:00
```

Once the session starts, execute the tests:

```bash
$ cd $HOME/pkg/trilinos-12.12.1-Source/build/
$ make test
Running tests...
Test project /home1/01918/pisciune/pkg/trilinos-12.12.1-Source/build
      Start  1: Zoltan_test_get_callbacks_MPI_4
 1/12 Test  #1: Zoltan_test_get_callbacks_MPI_4 ........   Passed    1.00 sec
      Start  2: Zoltan_ch_ewgt_zoltan_parallel
 2/12 Test  #2: Zoltan_ch_ewgt_zoltan_parallel .........   Passed   37.22 sec
      Start  3: Zoltan_ch_ewgt_parmetis_parallel
 3/12 Test  #3: Zoltan_ch_ewgt_parmetis_parallel .......   Passed   19.21 sec
      Start  4: Zoltan_ch_simple_zoltan_parallel
 4/12 Test  #4: Zoltan_ch_simple_zoltan_parallel .......   Passed   58.17 sec
      Start  5: Zoltan_ch_simple_parmetis_parallel
 5/12 Test  #5: Zoltan_ch_simple_parmetis_parallel .....   Passed   26.50 sec
      Start  6: Zoltan_ch_simple3d_zoltan_parallel
 6/12 Test  #6: Zoltan_ch_simple3d_zoltan_parallel .....   Passed    0.27 sec
      Start  7: Zoltan_ch_simple3d_parmetis_parallel
 7/12 Test  #7: Zoltan_ch_simple3d_parmetis_parallel ...   Passed    0.27 sec
      Start  8: Zoltan_ch_vwgt_zoltan_parallel
 8/12 Test  #8: Zoltan_ch_vwgt_zoltan_parallel .........   Passed   44.94 sec
      Start  9: Zoltan_ch_vwgt_parmetis_parallel
 9/12 Test  #9: Zoltan_ch_vwgt_parmetis_parallel .......   Passed   20.19 sec
      Start 10: Zoltan_ch_vwgt2_zoltan_parallel
10/12 Test #10: Zoltan_ch_vwgt2_zoltan_parallel ........   Passed   12.78 sec
      Start 11: Zoltan_ch_vwgt2_parmetis_parallel
11/12 Test #11: Zoltan_ch_vwgt2_parmetis_parallel ......   Passed    3.96 sec
      Start 12: Zoltan_hg_simple_zoltan_parallel
12/12 Test #12: Zoltan_hg_simple_zoltan_parallel .......   Passed   76.33 sec

100% tests passed, 0 tests failed out of 12

Label Time Summary:
Zoltan    = 1104.74 sec*proc (12 tests)

Total Test time (real) = 301.46 sec
```