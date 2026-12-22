---
layout: post
title: "XMRig for Windows 7 SP1"
date: 2026-12-22 17:34:00 +0100
categories: project technology
---

###### TL;DR: I forked XMRig and added "support" for Windows 7

## This post doubles as a guide to building the binaries required to use this modified build.

Please note, the source files found at [github/colossalrhia/xmrig](https://github.com/ColossalRhia/xmrig) come with absolutely no quality assurance, insurance, guarantee or warranty of any kind. They are served "as-is", and your use of them is entirely at your own risk. Furthermore, these source files have been **built**, but never *run*. If you encounter errors, it is entirely up to you to diagnose them, yourself.

## Building

Step-by-step. Requirements:
- Debian 13 or Ubuntu 24 machine, to build the binaries. A VM will work, but be considerably slower. I will not guide you through setting either up.
- On your linux machine:
- - Install dependencies: `sudo apt update && sudo apt install git build-essential cmake mingw-w64 -y`.
- - Clone `git clone https://github.com/colossalrhia/xmrig.git`, enter it (`cd xmrig`) and `git clone -b v1.51.0 https://github.com/libuv/libuv.git`. You will need libuv later. All commands from here on out are ran from within this `xmrig` folder (some commands further down require no spaces in the absolute path to this folder).
- - Create the toolchain file, using this monolith of a command:

```bash
cat > tc.cmake <<'EOF'
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_SYSTEM_PROCESSOR x86_64)
set(CMAKE_C_COMPILER x86_64-w64-mingw32-gcc-posix)
set(CMAKE_CXX_COMPILER x86_64-w64-mingw32-g++-posix)
set(CMAKE_RC_COMPILER x86_64-w64-mingw32-windres)
EOF
```
- - Build `libuv`: `cmake -S libuv -B uvb -DCMAKE_TOOLCHAIN_FILE=$PWD/tc.cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF && cmake --build uvb -j$(nproc)`
- - Make the `inc` folder: `mkdir inc`
- - Create capitalised aliases for `Windows.h`, `Objbase.h` and `Shobjidl.h` header files, like so: `for h in Windows.h Objbase.h Shobjidl.h; do ln -s /usr/x86_64-w64-mingw32/include/${h,,} inc/$h; done`.
- - Make with `cmake`: `cmake -S . -B build-win7 -DCMAKE_TOOLCHAIN_FILE=$PWD/tc.cmake   -DCMAKE_BUILD_TYPE=Release   -DWITH_HWLOC=OFF -DWITH_TLS=OFF -DWITH_OPENCL=OFF -DWITH_CUDA=OFF   -DUV_INCLUDE_DIR=$PWD/libuv/include -DUV_LIBRARY=$PWD/uvb/libuv.a   -DCMAKE_C_FLAGS=-I$PWD/inc -DCMAKE_CXX_FLAGS=-I$PWD/inc   -DCMAKE_EXE_LINKER_FLAGS=-static` (yes, this is all one line).
- - Make the Windows 7 executable with `cmake`: `cmake --build build-win7 -j$(nproc)`.
- - **OPTIONAL** check the output for Windows 8+ imports, which would cause errors: `x86_64-w64-mingw32-objdump -p build-win7/xmrig-notls.exe | grep -E "PreciseAsFileTime|WaitOnAddress|WakeByAddress|api-ms-win"` (should return nothing).
- Move it to your Windows machine (USB, cloud storage, whatever you want).
- Run it the way you would run normal XMRig, but on Windows 7 (SP1, 64-bit).

## Now then, let's discuss the *why* for such an atrocity

In all honesty, I just wanted to see what would be sacrificed.  
In case you're also curious, it sacrifices:
- tls
- hwloc
- opencl
- cuda
- and some thread tuning

In fewer words, it'll probably run worse than an older release of XMRig with actual Windows 7 (SP1, 64-bit) support.
