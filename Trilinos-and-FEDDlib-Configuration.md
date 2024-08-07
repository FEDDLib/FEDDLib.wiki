# UpToDate configuration/ installation options for Trilinos and FEDDLib

Just some notes on changes in installation and configuration details for building FEEDLib and Trilinos - please indicate if you operate on Linux/ Mac / Windows

@IMPORTANT
We concluded that we will always stay on the newest release branch of Trilinos and update when new release is added 
Currently (June 2024): **trilinos-release-15-1-branch**

## Local

## Fritz

### Example: Do-configure for Trilinos trilinos-release-15-1-branch

!/bin/bash                                                                                                                                                                                                

TYPE=RELEASE

BASE_DIR=/home/hpc/k105be/k105be12/Storage_Folder_FEDDLib/Trilinos_UpToDate/Trilinos/ #Source
INSTALL_DIR=/home/hpc/k105be/k105be12/Installation/Trilinos_UpToDate/build/  #Build

UMFPACK=/home/hpc/k105be/k105be12/Installation/TPL/UMFPACK/install/

rm -rf CMake*

cmake \
    -D CMAKE_BUILD_TYPE:STRING=$TYPE \
    -D CMAKE_INSTALL_PREFIX:STRING=$INSTALL_DIR \
    -D CMAKE_C_FLAGS:STRING="-O2 -Wno-format-security -DH5_HAVE_PARALLEL -DSHYLU_NODEBASKER -DNDEBUG -fPIC -DFROSCH_TIMER_DETAILS=2" \
    -D CMAKE_CXX_FLAGS:STRING="-O2 -Wno-format-security -DH5_HAVE_PARALLEL -DSHYLU_NODEBASKER -DNDEBUG -fPIC -DFROSCH_TIMER_DETAILS=2" \
    -D CMAKE_C_COMPILER=mpiicc \
    -D CMAKE_CXX_COMPILER=mpiicpc \
    -D CMAKE_Fortran_COMPILER=mpiifort \
    -D CMAKE_CXX_STANDARD:STRING=17 \
    -D MPI_EXEC_MAX_NUMPROCS:STRING=8 \
    -D Trilinos_ENABLE_Fortran:BOOL=ON \
    -D BUILD_SHARED_LIBS:BOOL=OFF \
    -D Trilinos_ENABLE_Fortran:BOOL=ON \
    -D Trilinos_ENABLE_OpenMP:BOOL=OFF \
    -D Trilinos_ENABLE_Teuchos:BOOL=ON \
    -D Trilinos_ENABLE_Epetra:BOOL=ON \
    -D Trilinos_ENABLE_EpetraExt:BOOL=ON \
    -D Trilinos_ENABLE_AztecOO:BOOL=ON \
    -D Trilinos_ENABLE_Belos:BOOL=ON \
    -D Trilinos_ENABLE_Anasazi:BOOL=ON \
    -D Trilinos_ENABLE_Amesos:BOOL=ON \
    -D Trilinos_ENABLE_Amesos2:BOOL=ON \
    -D Trilinos_ENABLE_NOX:BOOL=ON \
    -D Trilinos_ENABLE_Zoltan:BOOL=ON \
    -D Trilinos_ENABLE_Zoltan2:BOOL=ON \
    -D Trilinos_ENABLE_Ifpack2:BOOL=ON \
    -D Trilinos_ENABLE_ML:BOOL=ON \
    -D Trilinos_ENABLE_Rythmos:BOOL=ON \
    -D Trilinos_ENABLE_Thyra:BOOL=ON \
    -D Trilinos_ENABLE_Teko:BOOL=ON \
    -D Trilinos_ENABLE_ShyLU_DDFROSch:BOOL=ON \
    -D Trilinos_ENABLE_Stratimikos:BOOL=ON \
    -D Trilinos_ENABLE_MueLu:BOOL=OFF \
    -D TPL_FIND_SHARED_LIBS:BOOL=ON \
    -D TPL_ENABLE_DLlib:BOOL=OFF \
    -D TPL_ENABLE_Pthread:BOOL=ON \
    -D TPL_ENABLE_MPI:BOOL=ON \
    -D TPL_ENABLE_Boost:BOOL=ON \
    -D TPL_ENABLE_LAPACK:BOOL=ON \
    -D Trilinos_ENABLE_OpenMP:BOOL=OFF \
    -D TPL_ENABLE_Matio:BOOL=OFF \
    -D TPL_ENABLE_MPI:BOOL=ON \
    -D TPL_ENABLE_METIS:BOOL=ON \
    -D TPL_ENABLE_BLAS:BOOL=ON \
    -D TPL_ENABLE_ParMETIS:BOOL=ON \
    -D Tpetra_INST_INT_INT:BOOL=ON \
    -D Tpetra_INST_INT_LONG_LONG:BOOL=OFF \
    -D Amesos2_ENABLE_MUMPS:BOOL=ON \
    -D Amesos2_ENABLE_PARDISO_MKL:BOOL=ON \
    -D TPL_ENABLE_PARDISO_MKL:BOOL=ON \
    -D TPL_ENABLE_MKL:BOOL=ON \
    -D PARDISO_MKL_LIBRARY_DIRS:PATH="${MKLROOT}/lib/intel64" \
    -D PARDISO_MKL_INCLUDE_DIRS:PATH="${MKLROOT}/include" \
    -D PARDISO_MKL_LIBRARY_NAMES:STRING="mkl_intel_ilp64;mkl_sequential;mkl_core;mkl_rt" \
    -D MKL_LIBRARY_DIRS:FILEPATH="${MKLROOT}/lib/intel64" \
    -D MKL_INCLUDE_DIRS:FILEPATH="${MKLROOT}/include" \
    -D MKL_LIBRARY_NAMES:STRING="mkl_intel_ilp64;mkl_sequential;mkl_core;mkl_rt" \
    -D BLAS_LIBRARY_DIRS:STRING="${MKLROOT}/lib/intel64" \
    -D BLAS_LIBRARY_NAMES:STRING="mkl_intel_ilp64;mkl_sequential;mkl_core" \
    -D LAPACK_LIBRARY_DIRS:STRING="${MKLROOT}/lib/intel64" \
    -D LAPACK_LIBRARY_NAMES:STRING="mkl_intel_ilp64;mkl_sequential;mkl_core" \
    -D Trilinos_EXTRA_LINK_FLAGS:STRING="-L${MKLROOT}/lib/intel64 -lmkl_intel_ilp64 -lpthread -ldl -qmkl" \
    -D TPL_ENABLE_UMFPACK:BOOL=ON \
    -D TPL_UMFPACK_LIBRARIES:STRING="/home/hpc/k105be/k105be12/Installation/TPL/UMFPACK/install/lib/libumfpack.a;/home/hpc/k105be/k105be12/Installation/TPL/UMFPACK/install/lib/libamd.a" \
    -D UMFPACK_INCLUDE_DIRS:PATH=$UMFPACK/include \
    -D TPL_ENABLE_Boost:BOOL=ON \
    -D Boost_INCLUDE_DIRS:PATH=$BOOST \
    -D EpetraExt_USING_HDF5:BOOL=ON \
    -D TPL_ENABLE_HDF5:BOOL=ON \
    -D HDF5_LIBRARY_DIRS:PATH=$HDF5/.libs \
    -D HDF5_INCLUDE_DIRS:PATH=$HDF5/ \
    -D Trilinos_ENABLE_TESTS:BOOL=ON \
    -D NOX_ENABLE_TESTS:BOOL=ON \
    -D Trilinos_ENABLE_CONFIGURE_TIMING=ON \
    -D Trilinos_ENABLE_PACKAGE_CONFIGURE_TIMING=ON \
$BASE_DIR

### Example Do-configure for FEDDLib

!/bin/bash

BUILD_TYPE=RELEASE



TRILINOS_DIR=/home/hpc/k105be/k105be12/Installation/Trilinos_UpToDate
SOURCE_DIR=/home/hpc/k105be/k105be12/Storage_Folder_FEDDLib/FEDDLib_UpToDate/FEDDLib
INSTALL_DIR=/home/hpc/k105be/k105be12/Micro_Macro_BloodFlow/FEDDLib_UpToDate/build


rm -rf CMake*
cmake \
-D CMAKE_BUILD_TYPE:STRING=${BUILD_TYPE} \
-D CMAKE_C_COMPILER=mpiicc \
-D CMAKE_CXX_COMPILER=mpiicpc \
-D CMAKE_Fortran_COMPILER=mpiifort \
-D CMAKE_INSTALL_PREFIX:STRING=$INSTALL_DIR \
-D CMAKE_C_FLAGS:STRING="-D HAVE_EXPLICIT_INSTANTIATION -D FROSCH_Epetra64 -D WeUseTpetra -Wno-deprecated -Wno-sign-compare -Wno-unused-variable -D NEW_PARMETIS -D NEW_METIS -fpermissive -D -diag-disable=10441 -03 -D FROSCH_TIMER_DETAILS=2 -D HAVE_XPETRA_EPETRA -D FROSCH_COARSEOPERATOR_DETAIL_TIMERS" \
-D CMAKE_CXX_FLAGS:STRING="-D HAVE_EXPLICIT_INSTANTIATION -D FROSCH_Epetra64 -D WeUseTpetra -Wno-deprecated -Wno-sign-compare -Wno-unused-variable -D NEW_PARMETIS -D NEW_METIS -fpermissive -D -diag-disable=10441 -O3 -D FROSCH_TIMER_DETAILS=2 -D HAVE_XPETRA_EPETRA -D FROSCH_COARSEOPERATOR_DETAIL_TIMERS" \
-D CMAKE_CXX_STANDARD:STRING=14 \
-D MPI_EXEC_MAX_NUMPROCS:STRING=8 \
-D CMAKE_VERBOSE_MAKEFILE:BOOL=OFF \
-D FEDDlib_ENABLE_ALL_PACKAGES:BOOL=ON \
-D FEDDlib_ENABLE_TESTS:BOOL=ON \
-D TPL_FIND_SHARED_LIBS:BOOL=OFF \
-D TPL_ENABLE_MPI:BOOL=ON \
-D TPL_ENABLE_Trilinos:BOOL=ON \
-D Trilinos_INCLUDE_DIRS:PATH=$TRILINOS_DIR/include \
-D Trilinos_LIBRARY_DIRS:PATH=$TRILINOS_DIR/lib64 \
${SOURCE_DIR}


Needed: Spack-script 

## Amandus