
Steps:
1. First log in into Hopper cluster using following command on terminal (MAC)

        ssh -Y your_gmu_netid@hopper.orc.gmu.edu 
        password

2. Go to a directory where you want to install CMAQ

        cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ

3. create a directory and go inside of that directory

    mkdir test5.4
    
    cd test5.4/

4. Cloning CMAQv5.4 repository

    git clone -b main https://github.com/USEPA/CMAQ.git CMAQ_REPO

5. Loading required libraries that are alrady installed on Hopper cluster. If you want to install the required libraries on your own, you can follow these procedures from CMAQ website


    https://github.com/USEPA/CMAQ/blob/main/DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_build_library_gcc.md

Loading modules from Hopper cluster:

    module reset
    module load gnu10/10.3.0-ya
    module load openmpi/4.1.2-4a
    module load ioapi/3.2
    module list 

check if these modules are loaded

6. change directory to CMAQ_REPO

    cd CMAQ_REPO/

Here you'll see bldit_project.csh. The bldit_project.csh script will automatically replicate the CMAQ folder structure and copy every build and run script out of the repository so that you may modify them freely without version control.
In bldit_project.csh, modify the variable $CMAQ_HOME to identify the folder that you would like to install the CMAQ package under.


    vi bldit_project.csh (vi is is text editing command on linux)

change follwoing line on bldit_project.csh file

    set CMAQ_HOME = /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO

save and quit using :wq command

Run bldit_project.csh file.

    ./bldit_project.csh

7. Setting library path in config_cmaq.csh file

    vi config_cmaq.csh

go to case gcc section

set environment like this by replacing existing ones:

    setenv IOAPI_MOD_DIR /opt/sw/other/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/ioapi/3.2
    setenv IOAPI_INCL_DIR /opt/sw/other/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/ioapi/3.2/include
    setenv IOAPI_LIB_DIR  /opt/sw/other/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/ioapi/3.2/lib
    setenv NETCDF_LIB_DIR /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/netcdf-c-4.8.1-l3/lib

    setenv NETCDF_INCL_DIR /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/netcdf-c-4.8.1-l3/include
    setenv NETCDFF_LIB_DIR  /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/netcdf-fortran-4.5.3-4p/lib
    setenv NETCDFF_INCL_DIR /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/netcdf-fortran-4.5.3-4p/include
    setenv MPI_INCL_DIR /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0/openmpi-4.1.2-4a/include
    setenv MPI_LIB_DIR /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0/openmpi-4.1.2-4a/lib


In line 178 insert following environment variables by replacing existing ones

    setenv myFFLAGS "-w -fallow-argument-mismatch -ffixed-form -ffixed-line-length-132 -funroll-loops -finit-character=32"
    setenv myFRFLAGS "-ffree-form -ffree-line-length-none -funroll-loops -finit-character=32"
    setenv myCFLAGS "-w -fallow-argument-mismatch -O2 "
    setenv myLINK_FLAG  "-fopenmp" #openMP not supported w/ CMAQ
    setenv extra_lib ""


Save script and exit. Run config_cmaq.csh script.


    ./config_cmaq.csh gcc

It should say: compiler set to gcc

Linking libraries to lib folder.

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/lib/x86_64/gcc

we’ll link libraries from following path like this:

    ln -sf /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/5.4/CMAQ_REPO/lib/x86_64/gcc/* .
these are the libraries that I installed following CMAQ's manual. Link can be found here:

    https://github.com/USEPA/CMAQ/blob/main/DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_build_library_gcc.md 

I am not sure if other group members can link these libraries from my project directory or not. If it doesn't work, you can install these libraries on your own following above manual.

go to 

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/lib/x86_64/gcc/netcdf/lib

    ln -sf /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/5.4/LIBRARIES/netcdf-c-4.7.0-gcc9.3.0/lib/* .


8. compilation of CCTM, MCIP, ICON, BCON, Post processing scripts

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO

    ./config_cmaq.csh gcc (it should say compiler set to gcc)


CCTM compilation: 

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/CCTM/scripts
    ./bldit_cctm.csh gcc

Check like this:

    ls BLD_CCTM_v54_gcc/CCTM_v54.exe

if you see CCTM_v54.exe then cctm compilation success

ICON compilation:

go to

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/PREP/icon/scripts

    ./bldit_icon.csh gcc

    ls BLD_ICON_v54_gcc/ICON_v54.exe 
    
    BLD_ICON_v54_gcc/ICON_v54.exe

It means success

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/PREP/bcon/scripts 

    ./bldit_bcon.csh gcc

    ls BLD_BCON_v54_gcc/BCON_v54.exe
    
    BLD_BCON_v54_gcc/BCON_v54.exe

It means success compiling BCON



Postprocessing tools compilation

Go to

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/POST/hr2day/scripts

    ./bldit_hr2day.csh gcc

    ls BLD_hr2day_v54_gcc/hr2day_v54.exe
    BLD_hr2day_v54_gcc/hr2day_v54.exe

It means success


    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/POST/calc_tmetric/scripts

    ./bldit_calc_tmetric.csh gcc


    ls BLD_calc_tmetric_v54_gcc/calc_tmetric_v54.exe
    BLD_calc_tmetric_v54_gcc/calc_tmetric_v54.exe

It means success

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/POST/sitecmp/scripts

    ./bldit_sitecmp.csh gcc


    ls BLD_sitecmp_v54_gcc/sitecmp_v54.exe
    BLD_sitecmp_v54_gcc/sitecmp_v54.exe

It means success

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/POST/combine/scripts

    ./bldit_combine.csh gcc

    ls BLD_combine_v54_gcc/combine_v54.exe
    BLD_combine_v54_gcc/combine_v54.exe

It means success

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/POST/sitecmp_dailyo3/scripts

    ./bldit_sitecmp_dailyo3.csh gcc

    ls BLD_sitecmp_dailyo3_v54_gcc/sitecmp_dailyo3_v54.exe
    BLD_sitecmp_dailyo3_v54_gcc/sitecmp_dailyo3_v54.exe

Success!!

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/POST/writesite/scripts

    ./bldit_writesite.csh gcc

    ls BLD_writesite_v54_gcc/writesite_v54.exe
    BLD_writesite_v54_gcc/writesite_v54.exe

Success!!

MCIP compilation

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/PREP/mcip/src

    vi Makefile

modify in gfortran section like this:

    #...gfortran
    FC      = gfortran
    NETCDF = /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/5.4/LIBRARIES/netcdf-c-4.7.0-gcc9.3.0
    IOAPI_ROOT = /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/5.4/LIBRARIES/ioapi-3.2
    FFLAGS  = -O3 -I$(NETCDF)/include -I$(IOAPI_ROOT)/Linux2_x86_64gfort
    #FFLAGS = -g -O0  \   -ffpe-trap='invalid','zero','overflow','underflow'  \ -I$(NETCDF)/include -I$(IOAPI_ROOT)/#Linux2_x86_64
    #LIBS    = -L$(IOAPI_ROOT)/Linux2_x86_64 -lioapi  \ -L$(NETCDF)/lib -lnetcdff -lnetcdf
    LIBS    = -L$(IOAPI_ROOT)/Linux2_x86_64gfort -lioapi  \  -L$(NETCDF)/lib -lnetcdff -lnetcdf

Only gfortran section will be modified and comment out portland group and intel compiler section.

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/5.4/LIBRARIES/netcdf-c-4.7.0-gcc9.3.0/include

    ln -sf /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/5.4/LIBRARIES/netcdf-fortran-4.4.5-gcc9.3.0/include/* .
    ln -sf /opt/sw/spack/apps/linux-rhel8-x86_64_v2/gcc-10.3.0-openmpi-4.1.2/netcdf-fortran-4.5.3-4p/include/* .

    cd /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO/PREP/mcip/src

    make clean

    make

if you see mcip.exe then success



END of CMAQ installation
