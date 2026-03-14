# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

BambuStudio is a cross-platform (Windows, macOS, Linux) 3D printing slicer based on PrusaSlicer/Slic3r. It prepares 3D models for printing on Bambu Lab printers. Written in C++17, built with CMake, GUI uses wxWidgets + OpenGL.

## Fork Purpose

This is a fork of the upstream BambuStudio repo (as of early March 2026). The upstream CLI is broken (crashes), and the primary goal of this fork is to **fix and stabilize the CLI slicing mode** (`-DSLIC3R_GUI=OFF`). The working CLI is a dependency of the **Derezd** platform.

### Derezd Integration Context

**Derezd** is a subscription-based stream-to-print platform for 3D printing (repo: `~/Developer/derezd`). Designers upload 3D models; subscribers browse and print with one tap. The master STL/3MF never leaves Derezd's servers — only printer-specific G-code is generated on demand and streamed to the subscriber's printer.

BambuStudio's CLI is used as the **cloud slicer** in Derezd's architecture:
- Runs headless in a Docker container on a Linux VM (Sprint 3 of Derezd)
- Accepts STL/3MF input + printer profile → produces G-code
- G-code is ephemeral: generated, sent to the printer, then deleted
- Called via Derezd's slicer service API (`SLICER_SERVICE_URL`)
- Must support Bambu Lab printer profiles for proper G-code generation

The CLI must reliably handle: model loading, preset/profile resolution, slicing, and G-code export — without any GUI or display dependencies.

## Build Commands

### macOS
```bash
# Build dependencies first (one-time)
./BuildMac.sh -d
# Build the slicer
./BuildMac.sh -s
# Options: -a arm64|x86_64|universal, -x (Ninja instead of Xcode), -c Debug|Release
```

### Linux
```bash
# Install system deps and build external deps
./BuildLinux.sh -u -d
# Build BambuStudio
./BuildLinux.sh -s
# Generate AppImage
./BuildLinux.sh -i
# Requires 10GB RAM and 10GB disk
```

### Windows
```
build_win.bat -ARCH x64 -CONFIG Release -STEPS all
# Requires Visual Studio 2019+
```

### Manual CMake build
```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . -j$(nproc)
```

### Key CMake options
- `-DSLIC3R_BUILD_TESTS=ON` — build unit tests
- `-DSLIC3R_GUI=OFF` — build without GUI (CLI only)
- `-DSLIC3R_ASAN=ON` — enable AddressSanitizer
- `-DSLIC3R_STATIC=ON` — static linking (default on Windows/macOS)
- `-DSLIC3R_PCH=ON` — precompiled headers (default ON)

## Testing

Tests use **Catch2** framework. Enable with `-DSLIC3R_BUILD_TESTS=ON`.

```bash
# Build and run all tests
cmake --build build --target <test_target>
cd build && ctest

# Test directories under tests/:
#   libslic3r/    - core engine tests
#   fff_print/    - FFF printing tests
#   sla_print/    - SLA printing tests
#   libnest2d/    - nesting algorithm tests
#   slic3rutils/  - utility tests
```

## Architecture

### Core Libraries

**src/libslic3r/** — Core slicing engine (no GUI dependency)
- `Print`, `PrintObject` — orchestrate the slicing pipeline
- `Model`, `TriangleMesh` — 3D model representation
- `Layer`, `ExtrusionPath` — sliced layer and toolpath data
- `GCode/` — G-code generation and encoding
- `Fill/` — infill pattern algorithms
- `Support/` — support structure generation
- `Format/` — file I/O (STL, OBJ, STEP, 3MF, AMF)
- `Arachne/` — variable-width perimeter generation
- `Algorithm/` — pathfinding (A*, JPS), line segmentation
- `SLA/` — stereolithography-specific processing

**src/slic3r/GUI/** — wxWidgets-based GUI
- `Gizmos/` — 3D manipulation tools (move, rotate, scale, cut, etc.)
- `Printer/` — device interface and file management
- `Widgets/` — custom UI components
- `Jobs/` — background task management
- `GCodeRenderer/` — G-code visualization
- `DeviceCore/`, `DeviceTab/` — Bambu device connectivity

**src/slic3r/** — application layer connecting engine + GUI, configuration management

**src/platform/** — platform-specific code (`unix/`, `osx/`, `msw/`)

### Bundled Third-Party (in src/)
Key bundled libraries: clipper/clipper2 (polygon clipping), libnest2d (bin packing), admesh (STL repair), qhull (convex hulls), ImGui/ImGuizmo, hidapi, cereal (serialization).

### Namespaces
Primary namespace is `Slic3r`, with sub-namespaces per module (e.g., `Slic3r::GUI`, `Slic3r::GCode`).

### Dependencies (external)
Boost (>=1.83), Intel TBB, OpenSSL, CURL, Eigen3, wxWidgets (>=3.0), OpenGL/GLEW, glfw3, NLopt, OpenVDB, CGAL, OCCT, zlib, libpng, libjpeg, libtiff, cereal, EXPAT. Managed via separate build system in `deps/`.

## Key Files

- `version.inc` — version number definitions
- `deps/CMakeLists.txt` — external dependency build system
- `resources/` — icons, profiles, localization files
- `bbl/` — Bambu Lab i18n integration
- `cmake/` — custom CMake modules

## Compiler Notes

- C++17 required
- MSVC: uses `/MP` (parallel), `/bigobj`, suppresses conversion warnings (C4244, C4267)
- GCC/Clang: `-Wall`, `-Werror=return-type`, various `-Wno-*` suppressions
- macOS: deployment target 10.15, `-Werror=partial-availability`
- Linux ARM: `-fsigned-char` for consistency
