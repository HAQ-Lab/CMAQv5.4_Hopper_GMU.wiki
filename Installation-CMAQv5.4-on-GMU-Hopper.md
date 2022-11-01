##Installation CMAQv5.4 on GMU Hopper

Steps::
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

5. Loading required libraries that are alrady installed on Hopper cluster 

If you want to install the required libraries on your own, you can follow these procedures from CMAQ website

https://github.com/USEPA/CMAQ/blob/main/DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_build_library_gcc.md

Loading modules from Hopper cluster:

module reset

module load gnu10/10.3.0-ya

module load openmpi/4.1.2-4a

module load ioapi/3.2

module list (check if these modules are available)

6. change directory to CMAQ_REPO

cd CMAQ_REPO/

the bldit_project.csh script will automatically replicate the CMAQ folder structure and copy every build and run script out of the repository so that you may modify them freely without version control.

In bldit_project.csh, modify the variable $CMAQ_HOME to identify the folder that you would like to install the CMAQ package under.


vi bldit_project.csh (vi is is text editing command on linux)

change follwoing line on bldit_project.csh file

set CMAQ_HOME = /projects/HAQ_LAB/mrasel/cmaq/Build_CMAQ/test5.4/CMAQ_REPO

save and quit using :wq command

Run bldit_project.csh file.

./bldit_project.csh


