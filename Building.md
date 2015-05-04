# Building
Below are instructions on how to build the kernel

### Preparing for the build
First, you'll need to make sure you have the following installed:
* LLVM + Clang
* CMake

Next, make a directory for the build files to go (out of source build):
`mkdir build`

Then change into this directory and run CMake:
`cd build && cmake ../`