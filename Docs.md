# Functions
## `stacktrace::dump_stacktrace`
```cpp
inline void dump_stacktrace(size_t capture = -1U, std::ostream& os = std::cout, stack_printer printer = detail::default_print)`  
```
Automatically captures stacktrace, using [`stacktrace::stacktrace`](https://github.com/FloweyTheFlower420/stacktrace/wiki/Docs#stacktracestacktrace), and prints it out to `os`, using `printer`. The default behavior is to capture max possible stack frames, and then print to `std::cout` using the `detail::default_print` function  

**Params**: capture - max frames to capture (default: `-1U`)  
        os - the `std::ostream` to print to (default: `std::cout`)  
        printer - the printer to use to print the stacktrace (default: `detail::default_print`)  

```cpp
inline void dump_stacktrace(const symbol_stacktrace& st, std::ostream& os = std::cout, stack_printer printer = detail::default_print)`  
```
Prints `st` out to `os`, using `printer`. The default behavior is to capture max possible stack frames, and then print to `std::cout` using the `detail::default_print` function  

**Params**: st - the stacktrace to print  
        os - the `std::ostream` to print to (default: `std::cout`)  
        printer - the printer to use to print the stacktrace (default: `detail::default_print`)  
## `stacktrace::stacktrace`
```cpp
(inline) pointer_stacktrace stacktrace(size_t capture)
```

Captures a max of `capture` stack frames, and returns a `pointer_stacktrace` with all collected pointers. This may include frames that are not from your code, such as `_start`.  

**Params**: capture - max frames to capture  
**Return**: captured stacktrace  
**Notes**: This will include itself in the stacktrace. On windows, you can only capture up to `MAXUSHORT` frames (passing in a value larger will cause it to capture only `MAXUSHORT` frames)
## `stacktrace::get_traced`
```cpp
(inline) symbol_stacktrace get_traced(const pointer_stacktrace& trace)
``` 

Converts a `pointer_stacktrace` to a `symbol_stacktrace`, using debug symbols in the current executable  

**Params**: trace - the pointer stacktrace from [`stacktrace::stacktrace`](https://github.com/FloweyTheFlower420/stacktrace/wiki/Docs#stacktracestacktrace)   
**Return**: symbolic stacktrace  
**Notes**: Compile with debug info included to get any usable info
