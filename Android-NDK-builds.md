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
HOGL builds require Android Studio 2.2 or newer with latest supported Android NDK.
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
    
