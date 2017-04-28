# Welcome to UTKL DRS4 wikipage

The code contained in this repository is the analysis package for the DRS4 data acquisition board by PSI (see more [here](https://www.psi.ch/drs/evaluation-board)).

## 1. How to compile and run the package
Requirements:
* The code is writen to run on 64-bit Linux and MacOS (Xcode required).
* ROOT (preferable ROOT 5.34.36, built using CMake) is required. ROOT environment variables need to be set before compiling or running the code. See [here](https://root.cern.ch/building-root) for the details on installing and setting-up ROOT system.
* CMake 3.xx is also required.

The code is built using normal CMake procedure. I emphasis again that ROOT needs to be installed and set-up before this step.
```bash
git clone https://github.com/UTKLgroup/DRS4.git
mkdir DRS4-build
cd DRS4-build
cmake ../DRS4
make
```
The code is provided with a main source `AnalysisChain.cpp` as an example of how to use the package. After the compilation, an executable named `AnalysisChain` will be produced. This executable takes two argument. The first own is the full path to the binary data file (`.bin` or `.dat`). The second argument is the number of events to be processed. If we set the second argument to `-1` then all events contained in the data file will be processed.
```bash
./AnalysisChain example.bin 100
```

