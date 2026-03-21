# 🍎 macOS OpenGL Setup (Clang + Homebrew + CMake)

This guide sets up a minimal OpenGL environment on macOS using **Clang**, **Homebrew**, and **CMake**.

---

## ✅ 1. Check if C++ compiler exists

```bash
clang --version
```

macOS comes with Clang via Xcode Command Line Tools.

### If not installed:

```bash
xcode-select --install
```

---

## ✅ 2. Check if Homebrew exists

```bash
brew --version
```

### If not installed:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## 📦 3. Install Dependencies

Install CMake and GLFW:

```bash
brew install cmake glfw
```

This installs:

* CMake (build system)
* GLFW (window + input handling)

---

## 📁 4. Project Structure

Recommended layout:

```
project/
├─ external/
│   ├─ glad/
│   ├─ glm/
│   └─ stb/
│
├─ src/
├─ shaders/
├─ assets/
└─ CMakeLists.txt
```

---

## 📐 5. GLAD Setup

Download from:
https://glad.dav1d.de/

Choose:

```
Language: C/C++
API: OpenGL
Version: 4.1 (macOS maximum)
Profile: Core
```

Place files into:

```
external/glad/
├─ include/
└─ src/glad.c
```

---

## 🧮 6. GLM Setup (Optional but Recommended)

Download from: https://github.com/g-truc/glm

Place:

```
external/glm/glm/
```

(No build required — header-only)

---

## 🖼️ 7. stb_image Setup

Download from: https://github.com/nothings/stb

Place:

```
external/stb/include/stb_image.h
external/stb/src/stb_image.cpp
```

Inside `stb_image.cpp`:

```cpp
#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"
```

---

## ⚙️ 8. CMake Configuration

Example `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(boxi)

set(CMAKE_CXX_STANDARD 17)

# Find GLFW from Homebrew
find_package(glfw3 3.3 REQUIRED)

file(GLOB SOURCES src/*.cpp)

add_executable(boxi
  ${SOURCES}
  external/glad/src/glad.c
  external/stb/src/stb_image.cpp
)

target_include_directories(boxi PRIVATE 
  external/glad/include
  external/stb/include
  external/glm
)

target_link_libraries(boxi glfw)
```

---

## 🏗️ 9. Build Project

From project root:

```bash
cmake -S . -B build
cmake --build build
```

---

## ▶️ 10. Run Executable

```bash
./build/boxi
```

---

## ⚠️ macOS Notes

* OpenGL is limited to **version 4.1**
* Apple has deprecated OpenGL (Metal is the modern alternative)
* For learning purposes, OpenGL still works perfectly

---

## 🚀 Summary

You now have:

* Clang → compiler
* Homebrew → package manager
* CMake → build system
* GLFW → window/input
* GLAD → OpenGL loader
* GLM → math
* stb_image → texture loading

This setup is enough to build and run OpenGL applications on macOS.

---
