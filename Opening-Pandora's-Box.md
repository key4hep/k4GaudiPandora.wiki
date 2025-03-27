This is a wiki dedicated to (re-)building expertise with PandoraPFA to do particle flow reconstruction.


It's broadly organized along the lines of

# TODO list for organization
- [ ] General structure
- [ ] Individual pages for different parts

# PandoraPFA general information

- How does `PandoraPFA` work? (high level description)
- What is a Pandora algorithm?
- How to configure Pandora
- How to develop a Pandor algorithm

## PandoraPFA in Gaudi / Marlin

- How does it wrap and steer PandoraPFA?
- What are the parameters?
- How / where does the conversion from EDM4hep / LCIO -> Pandora EDM happen?

## Compiling and running a local version of PandoraPFA/LCContent

1. You'll first need a local version of LCContent:
     a. `git clone https://github.com/PandoraPFA/LCContent.git`
     b. `cd LCContent`
     c. `git checkout tags/v03-01-06` (or whichever version you'd like)
     d. You'll need to point LCContent to the running version of PandoraPFA
          i. In **_CMakeLists.txt_**, add `set(CMAKE_MODULE_PATH "/opt/spack/opt/spack/linux-almalinux9-x86_64/gcc-11.3.1/pandorapfa-4.8.1-lnq2xrwhmmjsd4hpwetkwsf55rjwbu53/cmakemodules")`  above `include(PandoraCMakeSettings)`
     e. You'll need to edit where `MacroCheckPackageLibs` and `MacroCheckPackageVersion` are found
          i. In **_cmake/LCContentConfig.cmake.in_** and **_cmake/LCPandoraContentConfig.cmake.in_**, change `INCLUDE( "@PANDORA_CMAKE_MODULES_PATH@/MacroCheckPackageLibs.cmake" )` to 'INCLUDE( "MacroCheckPackageLibs" )'
          ii. In **_cmake/LCContentConfigVersion.cmake.in_** and **_cmake/LCPandoraContentConfigVersion.cmake.in_**, change `INCLUDE( "@PANDORA_CMAKE_MODULES_PATH@/MacroCheckPackageLibs.cmake" )` to `INCLUDE( "MacroCheckPackageLibs" )`
     f. `mkdir build && cd build`
     g. `cmake -B . -S ../ -DCMAKE_CXX_STANDARD=20 -DCMAKE_INSTALL_PREFIX=$(pwd)/../install`
     h. `make -j 4 install`
2. You'll also need a version of DDMarlinPandora
     a. `git clone https://github.com/MuonColliderSoft/DDMarlinPandora.git`
     b. `cd DDMarlinPandora`
     c. `git checkout tags/v00-14-MC` (or whichever version you'd like)
     d. `mkdir build && cd build`
     e. `cmake -B . -S ../ -DCMAKE_CXX_STANDARD=20 -DCMAKE_INSTALL_PREFIX=$(pwd)/../install -DLCContent_DIR=/<your path to>/LCContent/install/`
          i. Point `-DLCContent_DIR` to wherever you installed LCContent
          ii. The output of cmake should verify which version of LCContent is being picked up.
     f. `make -j 4 install`
3. You'll need to swap your path to `libDDMarlinPandora.so` in `$MARLIN_DLL`. One way to do this is below, though a cleaner method probably exists.
     a. `echo $MARLIN_DLL`
     b. Find the listed path to `libDDMarlinPandora.so`(mine is `/opt/spack/opt/spack/linux-almalinux9-x86_64/gcc-11.3.1/ddmarlinpandora-0.14-m2wmh6ygxhvoe5jwwioxejbk356mxlvs/lib/libDDMarlinPandora.so`). 
     c. In a text editor, find and replace the current path with `<your path to>/DDMarlinPandora/install/lib/libDDMarlinPandora.so`. Copy the entire new variable. 
     d. Override `$MARLIN_DLL` with the edited version with `export MARLIN_DLL=<paste the edited variable>`
4. Now the local versions of LCContent and DDMarlinPandora will both be picked up by `k4run`. You should be able to verify this by searching for something like: `AIDA                 INFO Loading library /<your path>/DDMarlinPandora/install/lib/libDDMarlinPandora.so` in the terminal output.
5. Subsequent logins will only require you to re-do step 3. 

# Existing algorithms in LCContent

- (High level description of LCContent?)
- Description of individual algorithms and their parameters
  - Automatic extraction of parameters (and defaults)?