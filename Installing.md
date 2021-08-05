# Dependancies
Make sure that you have the supported compilers:
- MSVC
- g++
- clang
## Windows
No deps needed
## Linux/MacOS
You need either [libbacktrace](https://github.com/ianlancetaylor/libbacktrace) or libbfd
# Building
## Linux
Make sure you have `cmake` and `make` installed, then run
```bash
mkdir build
cd build
cmake ..
sudo make install
```
## Windows


# Usage
To use this after you installed it, add
```cmake
find_package(stacktrace CONFIG REQUIRED)
target_link_libraries(yourapp stacktrace)
```
to your cmake file to be able to use `#include <stacktrace.h>`