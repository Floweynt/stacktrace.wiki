# Building
Make sure that you have the supported compilers:
- MSVC
- g++

## Linux
Make sure you have `cmake`, `make`, and `g++` installed, then run
```bash
mkdir build; cd build
cmake ..
make
```
Then you can link against the `libstacktrace.a` file
## Windows
Install Visual Studio 2019, with the CMake for C++ module. You can then compile the project, and find the `.lib` file in `out/build/[build config]/`