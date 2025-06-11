
### Basic Vector Usage

```cpp
#include "ESP32-PSRAM.h"

void setup() {
  Serial.begin(115200);
  
  // Create a vector in PSRAM
  VectorPSRAM<int> psram_vector;
  
  // Add elements
  for(int i = 0; i < 1000; i++) {
    psram_vector.push_back(i);
  }
  
  Serial.printf("Vector size: %d\n", psram_vector.size());
  Serial.printf("First element: %d\n", psram_vector.front());
  Serial.printf("Last element: %d\n", psram_vector.back());
}
```

### File Operations

```cpp
#include "ESP32-PSRAM.h"

void setup() {
  Serial.begin(115200);
  
  // Initialize PSRAM file system
  if (!PSRAM.begin()) {
    Serial.println("PSRAM initialization failed!");
    return;
  }
  
  // Create and write to a file
  auto file = PSRAM.open("test.txt", FILE_WRITE);
  if (file) {
    file.println("Hello PSRAM!");
    file.println("This is a test file.");
    file.close();
    Serial.println("File written successfully");
  }
  
  // Read from the file
  file = PSRAM.open("test.txt", FILE_READ);
  if (file) {
    Serial.println("File contents:");
    while (file.available()) {
      Serial.write(file.read());
    }
    file.close();
  }
}
```

### Stream-Based Ring Buffer

```cpp
#include "ESP32-PSRAM.h"

void setup() {
  Serial.begin(115200);
  
  // Create a ring buffer in PSRAM with 1024 bytes capacity
  RingBufferStreamPSRAM buffer(1024);
  
  // Write data to the buffer
  buffer.print("Hello, Ring Buffer!");
  
  // Read and print the data
  while (buffer.available()) {
    Serial.write(buffer.read());
  }
}
```

### Typed Ring Buffer

```cpp
#include "ESP32-PSRAM.h"

// Define a custom data structure
struct SensorData {
  float temperature;
  float humidity;
  uint32_t timestamp;
};

void setup() {
  Serial.begin(115200);
  
  // Create a typed ring buffer for sensor data
  TypedRingBufferPSRAM<SensorData> dataBuffer(100);
  
  // Add some data
  SensorData reading = {25.4, 68.7, millis()};
  dataBuffer.push(reading);
  
  // Read data back
  SensorData result;
  if (dataBuffer.pop(result)) {
    Serial.printf("Temperature: %.1f°C, Humidity: %.1f%%\n", 
                 result.temperature, result.humidity);
  }
}
```
### STL With Custom Allocator 
```cpp
#include "ESP32-PSRAM.h"
#include <vector>
#include <deque>

// A vector of int in PRAM
std::vector<int, PSRAMAllocator<int>> my_vector;
// A deque of int in PRAM
std::deque<int, PSRAMAllocator<int>> my_deque;
...

```cpp
