# Welcome to UTKL DRS4 wikipage

The code contained in this repository is the analysis package for the DRS4 data acquisition board by PSI (see more [here](https://www.psi.ch/drs/evaluation-board)).

## 1. How to compile and run the package
Requirements:
* The code is writen to run on 64-bit Linux and MacOS (Xcode required).
* CERN ROOT (preferable ROOT 5.34.36, built using CMake) is required. ROOT environment variables need to be set before compiling or running the code. See [here](https://root.cern.ch/building-root) for the details on installing and setting-up ROOT system.
* CMake 3.xx is also required.

The code is built using normal CMake procedure. I emphasis again that ROOT needs to be installed and set-up before this step.
```bash
git clone https://github.com/UTKLgroup/DRS4.git
mkdir DRS4-build
cd DRS4-build
cmake ../DRS4
make
```


