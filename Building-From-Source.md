# Building From Source

Requirements: CMake 3.21 or newer, a C++20 compiler, Qt 6.5 or newer (Widgets, Multimedia, Network, Svg) and Ninja.

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
build/frontend/ionemu        # ionemu.exe on Windows, ionemu.app on macOS
```

`-DIONEMU_BUILD_FRONTEND=OFF` builds only the core and its command-line tools (`ionrun`, `ionrepair`, and `ionview` when SDL3 is present), which need no Qt.

The release packages come from the scripts in `release/`: `build_windows.sh` (a MinGW cross-build from Linux), `build_macos.sh` (on a Mac, with `macdeployqt`) and `build_linux_appimage.sh` (in an Ubuntu 22.04 container with linuxdeploy).

`ioncore/README.md` and `frontend/README.md` describe the code.
