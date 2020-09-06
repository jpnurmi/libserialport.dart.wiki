# Building libserialport for Android

## Overview

- Download and install the [Android NDK](https://developer.android.com/ndk)
- Follow the [instructions for building Autoconf projects](https://developer.android.com/ndk/guides/other_build_systems#autoconf)
  - See also [Supported ABIs](https://developer.android.com/ndk/guides/abis#sa)
- Finally, [bundle the pre-built native library](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)
  - In other words, copy `.libs/libserialport.so` to `<app>/android/app/src/main/jniLibs/<abi>`

## Examples

- [[armv7a-linux-androideabi]]
- [[aarch64-linux-android]]
- [[x86_64-linux-android]]
- [[i686-linux-android]]
