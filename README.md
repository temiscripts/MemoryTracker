# MemoryTracker

**MemoryTracker** is a small C++ library that helps you detect memory leaks, double frees, and forgotten deletes. It is designed as a learning tool for C++ memory management, as well as a lightweight system for tracking allocations in real projects.

---

## Features

- Tracks all dynamic memory allocations (`new` / `delete`)
- Detects memory leaks and reports them on program exit
- Detects double frees
- Can be used in a header-only manner
- Lightweight and easy to integrate into any C++ project

---

## Folder Structure

```
├── include/
│ └── MemoryTracker.hpp # Header file for the tracker
├── src/
│ └── MemoryTracker.cpp # Implementation file
├── tests/ # Test programs for verification
└── .gitignore # Git ignore rules
```

---

## Installation

**Clone the repository:**

```bash
git clone https://github.com/YourUsername/MemoryTracker.git
cd MemoryTracker
```

Build with CMake (optional but recommended):
```bash
mkdir build
cd build
cmake ..
make
```

---

## Usage
Include the header in your program:
```cpp
#include "MemoryTracker.hpp"
int main() {
    int* x = new int(5);
    delete x; // Tracker will monitor this
    return 0;
}
```

The tracker automatically reports memory leaks or double frees when the program exits.

---

## Contributing

Contributions are welcome!
Please submit pull requests for new features, bug fixes, or improvements.

---

## License

MIT License – free to use and modify.
