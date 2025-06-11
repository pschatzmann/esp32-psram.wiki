Here are a couple of examples that show how you can allocate the STL containers in PSRAM

```cpp
#include "esp32-psram.h"
#include <vector>
#include <deque>

// A vector of int in PSRAM
std::vector<int, AllocatorPSRAM<int>> my_vector;
// A deque of int in PSRAM
std::deque<int, AllocatorPSRAM<int>> my_deque;

```
