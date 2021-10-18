# Dependancies
Make sure that you have the supported compilers:
- MSVC
- g++
- clang
## Compatibility
### Stacktrace
| OS      | WinApi | `execinfo.h` | libbacktrace | libunwind |
| ------- | ------ | ------------ | ------------ | --------- |
| Windows | ✔️    | ❌           | ✔️          | ❔         |
| Linux   | ❌    | ✔️           | ✔️          | ✔️        |
| MacOS   | ❌    | ✔️           | ✔️          | ✔️        |
### Symbols
| OS      | No-op | WinApi | libbfd | libbacktrace | 
| ------- | ----- |------ | ------ | ------------ |
| Windows | ✔️    | ✔️   | ❌     | ✔️          |
| Linux   | ✔️    | ❌   | ✔️     | ✔️          |
| MacOS   | ✔️    | ❌   | ✔️     | ✔️          |
## Windows
No deps needed
## Linux/MacOS
You need either [libbacktrace](https://github.com/ianlancetaylor/libbacktrace) or libbfd. Depending on which you use, you'll need to add the flags `-DUSE_LIBBDF_DECODE=ON` or `-DUSE_BACKTRACE_DECODE=ON`
# Building
## Linux
Make sure you have `cmake` and `make` installed, then run
```bash
mkdir build
cd build
cmake .. [FLAGS]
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