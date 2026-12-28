# CPU Rasterizer & Light Transport

A CPU-side sandbox for implementing, testing, and comparing rendering and light-transport algorithms. Written in C++11 with a small Qt Widgets shell and built with CMake.

![C++11](https://img.shields.io/badge/C%2B%2B-11-blue.svg)
![Qt 5](https://img.shields.io/badge/Qt-5-informational.svg)
![CMake](https://img.shields.io/badge/build-CMake-064F8C.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

![Sample CPU render](https://user-images.githubusercontent.com/17414730/96547874-74f77400-12ca-11eb-9b92-d97175f049e0.jpeg)

> **Project status:** Work in progress. `main` currently runs `Ras2`, a small CPU ray tracer that writes a sequence of JPEG frames. A second, more complete path tracer (`Ras1`) is included but not wired into `main`. The Qt window is only a placeholder shell: rendering happens on the CPU before the window appears, and nothing is displayed in the window yet. Despite the repository name, the current code is ray-tracing/path-tracing prototype work and does not contain a triangle rasterizer yet.

## Contents

- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Build from source](#build-from-source)
  - [Windows (MinGW)](#windows-mingw)
  - [Windows (MSVC)](#windows-msvc)
  - [Qt Creator](#qt-creator)
  - [Linux and macOS (experimental)](#linux-and-macos-experimental)
- [Run and view the output](#run-and-view-the-output)
- [Switching renderers](#switching-renderers)
- [How the renderers work](#how-the-renderers-work)
- [Deployment](#deployment)
- [Known issues and limitations](#known-issues-and-limitations)
- [Roadmap](#roadmap)
- [License](#license)

## Repository layout

| Path | Purpose |
| --- | --- |
| `Rasterizer/CMakeLists.txt` | CMake project file (target `Rasterizer`) |
| `Rasterizer/src/main.cpp` | Entry point: runs the renderer, then opens the Qt window |
| `Rasterizer/src/mainwindow.h`, `.cpp`, `.ui` | Minimal Qt Widgets window (`MainWindow`, 800×600, empty placeholder) |
| `Rasterizer/src/raster1.h` | `Ras1` — smallpt-style CPU path tracer (header-only, namespace `Ras1`) |
| `Rasterizer/src/raster2.h` | `Ras2` — primary-ray sphere tracer with a 20-frame camera fly-through (namespace `Ras2`) |
| `Rasterizer/deps/glm-0.9.9.3/glm` | Vendored GLM 0.9.9.3 math library headers (only the headers are used by the build; the bundled `build/` directory is upstream build output) |
| `LICENSE` | MIT license |
| `.gitignore` | Qt Creator/CMake/compiler artifacts and generated binaries |

An earlier snapshot of the experiments is available on the `Weekend1` branch.

## Requirements

| Requirement | Details |
| --- | --- |
| **CMake** | 3.5 or newer |
| **Compiler** | A C++11-capable compiler (MinGW 8.1 64-bit, MSVC 2019, GCC, or Clang) |
| **Qt** | Qt 5 with the `Widgets` module (the project was developed with Qt 5.14.2 MinGW 64-bit; Qt 5.15 LTS works as well). The CMake file uses `find_package(Qt5 ...)`, so Qt 6 is not supported without changes. |
| **GLM** | Bundled in `Rasterizer/deps/glm-0.9.9.3/glm`; no separate install is needed |
| **OS** | Windows is the primary target. Linux and macOS need a small source tweak (see [Linux and macOS](#linux-and-macos-experimental)). |
| **Optional** | OpenMP (the path tracer contains an `#pragma omp parallel for` that is ignored unless OpenMP is enabled) |

## Build from source

```bash
git clone https://github.com/PenthiusX/Cpu-Rasterizer-LightTransport-.git
cd Cpu-Rasterizer-LightTransport-
```

### Fix `CMakeLists.txt` before configuring

The committed `Rasterizer/CMakeLists.txt` has two rough edges that prevent a clean out-of-the-box configure:

1. It lists `${SRC_DIR}/sphere.h` in the `add_executable(Rasterizer ...)` sources, but `Rasterizer/src/sphere.h` does not exist in the repository. CMake fails during generation (`Cannot find source file: .../src/sphere.h`).
2. `add_definitions(${GLM_DIR}/glm)` passes a directory path as a preprocessor definition. GCC/MinGW only warns about this, but the line serves no purpose because the include directory is already set with `include_directories()`. Remove it if your compiler complains.

Edit `Rasterizer/CMakeLists.txt`:

```diff
   add_executable(Rasterizer
     ${SRC_DIR}/main.cpp
     ${SRC_DIR}/mainwindow.cpp
     ${SRC_DIR}/mainwindow.h
     ${SRC_DIR}/mainwindow.ui
     ${SRC_DIR}/raster1.h
     ${SRC_DIR}/raster2.h
-    ${SRC_DIR}/sphere.h
   )
```

```diff
 include_directories(${GLM_DIR}/glm)
 link_directories(${GLM_DIR}/glm)
-add_definitions(${GLM_DIR}/glm)
```

### Windows (MinGW)

Install Qt 5 (for example through the Qt Online Installer: **Qt 5.15.2 → MinGW 8.1 64-bit**, or Qt 5.14.2 as used originally), CMake, and the matching MinGW toolchain. From the repository root:

```powershell
cmake -S Rasterizer -B Rasterizer/build -G "MinGW Makefiles" `
      -DCMAKE_PREFIX_PATH="C:/Qt/5.15.2/mingw81_64" `
      -DCMAKE_BUILD_TYPE=Release
cmake --build Rasterizer/build -j
```

- Adjust the `CMAKE_PREFIX_PATH` value to your Qt kit (if `qmake` is already on `PATH`, you can omit it).
- Build in **Release** mode. Debug builds of the path tracer are dramatically slower.
- The executable is `Rasterizer/build/Rasterizer.exe`.

### Windows (MSVC)

Install a Qt 5 MSVC kit (for example `msvc2019_64`) and Visual Studio 2019 or 2022 with the C++ desktop workload. From the repository root:

```powershell
cmake -S Rasterizer -B Rasterizer/build -A x64 `
      -DCMAKE_PREFIX_PATH="C:/Qt/5.15.2/msvc2019_64"
cmake --build Rasterizer/build --config Release
```

The executable is `Rasterizer/build/Release/Rasterizer.exe`. The architecture (`-A x64`) must match the Qt kit (64-bit).

### Qt Creator

1. Apply the `CMakeLists.txt` edits above.
2. Open `Rasterizer/CMakeLists.txt` (**File > Open File or Project**).
3. Select a Qt 5 kit (for example *Desktop Qt 5.14.2 MinGW 64-bit*) and click **Configure Project**.
4. Choose the **Release** build configuration, then build and run.

Rendered JPEGs are written to the process working directory (the build directory when launched from Qt Creator).

### Linux and macOS (experimental)

The code is written for Windows: `Rasterizer/src/raster1.h` defines the `RND` and `RND2` random macros only when `_WIN32` is defined, so compiling `main.cpp` on Linux or macOS fails with `'RND' was not declared in this scope`. To experiment, add a fallback after the existing Windows `#endif` in `raster1.h`:

```cpp
#if !defined(_WIN32)
#include <cstdlib>
#define RND  (2.0 * static_cast<double>(std::rand()) / RAND_MAX - 1.0)
#define RND2 (static_cast<double>(std::rand()) / RAND_MAX)
#endif
```

Then build with CMake using your Qt 5 installation. On Debian/Ubuntu:

```bash
sudo apt install build-essential cmake qtbase5-dev

cmake -S Rasterizer -B Rasterizer/build -DCMAKE_BUILD_TYPE=Release
cmake --build Rasterizer/build -j
cd Rasterizer/build && ./Rasterizer
```

On macOS with Homebrew:

```bash
brew install qt@5 cmake

cmake -S Rasterizer -B Rasterizer/build \
      -DCMAKE_PREFIX_PATH="$(brew --prefix qt@5)" \
      -DCMAKE_BUILD_TYPE=Release
cmake --build Rasterizer/build -j
cd Rasterizer/build && ./Rasterizer
```

If CMake produces a macOS app bundle instead of a plain executable, launch `Rasterizer/build/Rasterizer.app` (or run `open Rasterizer/build/Rasterizer.app`) and look for the JPEGs in the working directory you launched it from.

These platform builds are not tested by the project; expect to adjust includes or compiler flags.

## Run and view the output

Launch the executable, for example on Windows:

```powershell
cd Rasterizer/build
.\Rasterizer.exe
```

What happens:

1. `main()` calls `Ras2::render()` **before** creating `QApplication`. The process spends several seconds (Release build) tracing 1024×576 pixels for 20 camera frames before any application window is shown.
2. For each frame, a JPEG is written to the **current working directory**: `0Ras2.jpeg`, `1Ras2.jpeg`, …, `19Ras2.jpeg`. These images are the current output of the project — open them in any image viewer.
3. After rendering finishes, the blank `MainWindow` opens (800×600 with an empty central area and menu/status bars). Closing it exits the application.

Because the images are written relative to the working directory, run the executable from a folder where you want the files (for example `Rasterizer/build`) and where you have write permission. Existing files with the same names are overwritten on each run. Saving JPEGs requires Qt's JPEG image format plugin (`imageformats/qjpeg.dll` on Windows); it is present when running from a Qt kit and is copied by `windeployqt` when deploying.

## Switching renderers

`main.cpp` currently contains:

```cpp
int main(int argc, char *argv[])
{
//   std::thread ru =std::thread(render(1,400,10,1.5),this);
//   if(ru.joinable()){ru.detach();}
//    ::render(1,400,10,1.5);

    Ras2::render();

    QApplication a(argc, argv);
    MainWindow w;
    w.show();
    return a.exec();
}
```

To run the path tracer instead, replace `Ras2::render();` with:

```cpp
Ras1::render(1, 400, 10, 1.5);
```

and rebuild. `Ras1::render` takes `(int id, int size, int spp, double refr_index)`:

| Parameter | Meaning |
| --- | --- |
| `id` | Intended as a render/job identifier (currently unused inside the function) |
| `size` | Sets the internal camera resolution (`width = height = size`); the saved image is currently hard-coded to 400×400, so keep `size >= 400` (smaller values make `imageOutput()` read out of bounds) |
| `spp` | Number of accumulation passes; the loop runs `spp - 1` passes, writing an intermediate image after each one |
| `refr_index` | Index of refraction used by refractive (type `3`) objects in the scene |

The path tracer is much slower than `Ras2`. With the default `Ras1::render(1, 400, 10, 1.5)` it performs up to 9 accumulation passes over 400×400 pixels with recursive bounces up to depth 20, so start with a small `size`/`spp` and build in Release. It outputs intermediate files named `1save.jpeg`, `2save.jpeg`, … and a final `Ras1.jpeg` in the working directory.

### Renderer comparison

| | `Ras2` (default) | `Ras1` (not called by default) |
| --- | --- | --- |
| **Source** | `Rasterizer/src/raster2.h` | `Rasterizer/src/raster1.h` |
| **Type** | Primary-ray tracer (one bounce, no reflections) | smallpt-style path tracer with recursive bounces (max depth 20) |
| **Scene** | 3 spheres and a gradient sky | Cornell-box-style planes, 3 material spheres (diffuse, specular, refractive) and an emissive light sphere |
| **Shading** | `0.5 * (normal + baseColor)` for hits, vertical gradient otherwise | Emission plus diffuse, mirror, and refraction transport terms |
| **Sampling** | One jitter-free ray per pixel; unused `samplesPerPixel` variable | Per-pixel ray jitter, Halton sequence, optional `#pragma omp parallel for` |
| **Output** | `0Ras2.jpeg` … `19Ras2.jpeg` (1024×576, 20 camera frames) | `1save.jpeg` … `(spp-1)save.jpeg` and `Ras1.jpeg` (400×400) |

## How the renderers work

### `Ras2` — primary-ray sphere tracer

- **Camera**: `Cam` stores an origin, horizontal/vertical spans, and focal length. The image is 1024 wide at 16:9 (576 high).
- **Ray generation**: for each pixel `(x, y)`, normalized `(u, v)` coordinates index a point on an imaginary image plane placed at `origin - (0, 0, focalLength)`. The ray direction is `normalize(point - origin)`.
- **Geometry**: `Sphere` implements the `Collider` interface; `Scene::isHit()` intersects the ray against every collider and keeps the nearest hit in a `hit_record` (distance, point, normal, base color, front-face flag).
- **Shading**: if a sphere is hit, the color is `0.5 * (normal + baseColor)`; otherwise a sky gradient blends white and `(0.5, 0.7, 1.0)` based on the ray's vertical direction. This is a debug-style shading model — no lights, shadows, or bounces.
- **Animation**: the loop renders 20 frames while translating the camera origin by `0.07` along X and Y per frame, saving each frame as `t + "Ras2.jpeg"`.

### `Ras1` — path tracer

- The scene contains spheres and infinite planes implementing an `Obj` interface with `intersect()`, `normal()`, and material fields (`cl` color, `emission`, `type`).
- Material `type` values inside `trace()`: `1` = diffuse (random hemisphere direction added to the normal, weighted by `N·d`, material color, and `0.1`), `2` = specular (perfect mirror reflection), `3` = dielectric refraction using `refr_index`.
- Each hit adds an emission term; recursion stops at depth 20. Rays leaving the scene return black, and there is a single emissive light sphere in the scene.
- Sampling uses a Halton sequence; `Ras1::render()` calls `imageOutput()` after each pass to write incremental JPEGs.
- The `#pragma omp parallel for` before the pixel loop is ignored unless the build enables OpenMP (for example `-fopenmp` with MinGW/GCC or `/openmp` with MSVC).

## Deployment

The application is a dynamically linked Qt 5 GUI executable. To distribute it on Windows, run `windeployqt` from the Qt command prompt that matches the kit used to build, targeting the built executable:

```bat
cd Rasterizer\build
windeployqt --release --compiler-runtime Rasterizer.exe
```

(For an MSVC build, run it from `Rasterizer\build\Release` where `Rasterizer.exe` lives.)

Check that the folder contains:

- `Rasterizer.exe` and the required `Qt5*.dll` files,
- `platforms\qwindows.dll` (Qt platform plugin),
- the MinGW runtime DLLs (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll`) or the VC++ runtime when using MSVC,
- `imageformats\qjpeg.dll` — required for `QImage::save()` to write the `.jpeg` output files. If it was not copied, copy it manually from `<Qt kit>\plugins\imageformats\qjpeg.dll` into an `imageformats\` folder next to the executable.

Zip the whole folder (or wrap it with Inno Setup/NSIS) and test it on a machine without Qt. Because the program writes its JPEG output to the current working directory, launch it from a writable directory; avoid installing it somewhere read-only such as `Program Files` without changing the output paths in the code. Do not deploy a Debug build.

Linux/macOS packaging is not set up in this repository; use the usual Qt tools (`linuxdeploy`, `macdeployqt`) once the platform tweak above is applied.

## Known issues and limitations

- **Build blocker on `main`:** `CMakeLists.txt` references a missing `src/sphere.h`; see [Fix CMakeLists.txt](#fix-cmakeliststxt-before-configuring).
- **Windows-only random macros:** `RND`/`RND2` in `raster1.h` are only defined for `_WIN32`.
- **No live viewport:** the Qt window is an empty placeholder, and rendering runs synchronously before `QApplication` starts, so the UI appears frozen (no window at all) while rendering.
- **Header-only prototypes:** `raster1.h` and `raster2.h` define non-inline functions and global variables in headers. They are currently included only from `main.cpp`; including either header in multiple `.cpp` files would cause duplicate-symbol errors.
- **Hard-coded scenes and settings:** resolution, frame count, camera motion, object lists, and output filenames are compiled into `raster1.h`/`raster2.h`.
- **Performance:** no acceleration structure (BVH/grid) — every ray tests every object linearly — and rendering is single-threaded except for the optional OpenMP pragma in `Ras1`.
- **Output quirks:** images are written to the current working directory with relative names; `Ras1`'s saved image is always 400×400 regardless of `size` (and `size < 400` reads out of bounds); its `spp` loop runs `spp - 1` passes; its `id` parameter is unused; and both Halton generators are initialized with base 2 (the source itself notes the sampling is correlated).
- **Repository weight:** the vendored GLM tree includes its own `build/` folder (Visual Studio artifacts), which is not needed to build this project and makes clones much larger than necessary.
- **Qt 6:** `find_package(Qt5 ...)` and `Qt5::Widgets` are Qt 5-specific; no Qt 6 build has been set up.

## Roadmap

The repository is intended as a testbed for rendering and light-transport methods. Natural next steps:

- Display the rendered image in the Qt window and move rendering to a worker thread.
- Add a triangle-mesh rasterizer (vertex transforms, clipping, edge functions, depth buffer) alongside the ray tracers.
- Extend the light-transport side: more materials and emitters, next-event estimation/importance sampling, better sampling, and faster traversal.
- Move hard-coded scene/camera settings and image dimensions into parameters.

## License

Released under the MIT License — see [LICENSE](LICENSE). Copyright (c) 2020 Aditya Mattoo. GLM is bundled in `Rasterizer/deps/glm-0.9.9.3/glm` under its own license.
