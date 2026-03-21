# 🪟 Windows OpenGL Setup (MSVC + CMake)

This guide sets up a minimal OpenGL development environment on Windows using **MSVC**, **CMake**, and local dependencies.

---

## ✅ 1. Check if MSVC (C++ compiler) exists

Open **Developer Command Prompt** or normal terminal:

```bash
cl
```

If installed correctly, you’ll see version output.

### If not installed:

Install **Visual Studio Build Tools**
Select:

```
Desktop development with C++
```

This installs:

* MSVC compiler (`cl.exe`)
* Windows SDK

---

## ✅ 2. Check if CMake exists

```bash
cmake --version
```

### If not installed:

Download from: https://cmake.org/download/

During installation, make sure to select:

```
Add CMake to system PATH
```

---

## 📦 3. Project Dependencies Setup

We will use **local dependencies** inside the project.

### 📁 Recommended Folder Structure

```
project/
├─ external/
│   ├─ glfw/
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

## 🧰 4. GLFW Setup

Download GLFW source and place it here:

```
external/glfw/
```

Make sure it contains:

```
CMakeLists.txt
include/
src/
```

No manual installation needed.

---

## 📐 5. GLAD Setup

Download from: https://glad.dav1d.de/

Choose:

```
Language: C/C++
API: OpenGL
Version: 4.x
Profile: Core
```

Place files:

```
external/glad/
├─ include/
└─ src/glad.c
```

---

## 🧮 6. GLM Setup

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

# GLFW from local source
add_subdirectory(external/glfw)

# Source files
file(GLOB SOURCES src/*.cpp)

# Executable
add_executable(boxi
  ${SOURCES}
  external/glad/src/glad.c
  external/stb/src/stb_image.cpp
)

# Include directories
target_include_directories(boxi PRIVATE 
  external/glad/include
  external/stb/include
  external/glm
)

# Link libraries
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

Default MSVC output:

```
build/Debug/boxi.exe
```

---

## 🧠 Notes

* MSVC is the default compiler used by CMake on Windows
* No need to manually link system libraries (GLFW handles it)
* All dependencies are local → project is portable

---

## 🚀 Summary

You now have:

* MSVC → compiler
* CMake → build system
* GLFW → window/input
* GLAD → OpenGL loader
* GLM → math
* stb_image → texture loading

This setup is enough to build a basic OpenGL renderer or a small engine.

---
