## Overview
As of version 1.4 HOGL source tree can be build with Android NDK without any additional modifications.

Currently support architectures:
* x86
* x86_64
* armeabi-v7a
* arm64-v8a

Minimum supported platform (aka API level) is _android-24_

## Dependencies

### Android Studio
HOGL builds require Android Studio 2.2 or newer with the latest supported Android NDK.
Follow instructions at https://developer.android.com/ndk/guides/index.html to install and setup Android NDK.

### Libffi
While libffi is technically supported by AOSP it's not included in the NDK, and only the MIPS builds are officially supported.
The overall build procedure below includes instructions for building libffi. 

## Build

Here is a simple build procedure to build first build a local copy of libffi, complete hogl library
and two hogl unit-tests that can run on target.
This procedure should work on any Linux plaform supported by Android SDK.

    $ cd my-hogl-build    
    $ export NDK_MODULE_PATH=/full/path/to/my-hogl-build
    
    $ git clone https://github.com/maxk-org/libffi
    $ cd libffi
    $ ndk-build NDK_PROJECT_PATH=$(pwd) APP_BUILD_SCRIPT=$(pwd)/Android.mk APP_PLATFORM=android-24  APP_ABI=armeabi-v7a,arm64-v8a,x86,x86_64 APP_STL=c++_shared
    
    $ cd my-hogl-build
    $ git clone https://github.com/maxk-org/hogl
    $ cd hogl
    $ ndk-build NDK_PROJECT_PATH=$(pwd) APP_BUILD_SCRIPT=$(pwd)/Android.mk APP_PLATFORM=android-24  APP_ABI=armeabi-v7a,arm64-v8a,x86,x86_64 APP_STL=c++_shared
    
## Running native tests
Build instructions provided above generate two native executables that can be used with adb shell for simple testing and profiling.

    $ cd my-hogl-build/hogl
    $ adb push libs/arm64-v8a /data/local/tmp/hogl
      push: libs/arm64-v8a/hogl-stress-test -> /data/local/tmp/hogl/hogl-stress-test
      push: libs/arm64-v8a/hogl-basic-test -> /data/local/tmp/hogl/hogl-basic-test
      push: libs/arm64-v8a/libffi.so -> /data/local/tmp/hogl/libffi.so
      push: libs/arm64-v8a/libhogl.so -> /data/local/tmp/hogl/libhogl.so
      push: libs/arm64-v8a/libc++_shared.so -> /data/local/tmp/hogl/libc++_shared.so
    
    $ adb shell
    $ export LD_LIBRARY_PATH=/data/local/tmp/hogl
    $ /data/local/tmp/hogl/hogl-basic-test                              
      sizeof(hogl::record)  = 160
      sizeof(hogl::ringbuf) = 192
      ring: tail offset 128 head offset 152
      01500500788.536854467 (0) DEFAULT:0 HOGL:ERROR failed to add area TEST-AREA. already exists and is not reusable.
      01500500788.539362697 (2508230) DEFAULT:1 TEST-AREA:TRACE 286331153 572662306 858993459 1145324612
      01500500788.542301603 (2938906) DEFAULT:2 HOGL:RING:DEBUG new ring LOCKED(0x7a75e0c000): prio 100 capacity 1024 record-size 512
      01500500788.542308791 (7188) DEFAULT:3 HOGL:TLS:DEBUG created tls 0x7a761fd4f8. ring LOCKED(0x7a75e0c000)
      01500500788.542313895 (5104) LOCKED:0 TEST-AREA:INFO tls::ring 0x7a75e0c000
      01500500788.542315353 (1458) LOCKED:1 TEST-AREA:DEBUG debug message 1 2 3
      01500500788.542316447 (1094) LOCKED:2 TEST-AREA:ERROR error message 10 20 30 40 -000000050
      01500500788.542326291 (9844) LOCKED:3 TEST-AREA:WARN warning message (floating point) 1234.567
      ...
