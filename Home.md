Welcome to the stacktrace wiki!
This library aims to be simple, small, and portable, without the hassle of using boost.
Simple usage (one line!):
```cpp
#include "stacktrace.h"

int main()
{
  stacktrace::dump_stacktrace(10, std::cout); // dumps a max of 10 stack frames, then prints it to cout
}
```
Check out the more [advanced usage](https://github.com/FloweyTheFlower420/stacktrace/wiki/Advanced-Usage) if you need to do more than just printing a stacktrace. If you need help building the library, visit [this wiki page.](https://github.com/FloweyTheFlower420/stacktrace/wiki/Installing)