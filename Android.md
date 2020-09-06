## Overview

- Download and install the [Android NDK](https://developer.android.com/ndk)
- Follow the [instructions for building Autoconf projects](https://developer.android.com/ndk/guides/other_build_systems#autoconf)
  - See also [Supported ABIs](https://developer.android.com/ndk/guides/abis#sa)
- Finally, [bundle the pre-built native library](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)
  - In other words, copy `.libs/libserialport.so` to `<app>/android/app/src/main/jniLibs/<abi>`

Depending on which ABIs you want to support, the final structure should be something like this:
```
<app>/android/app/src/main/jniLibs/
├── arm64-v8a
│   └── libserialport.so
├── armeabi-v7a
│   └── libserialport.so
├── x86
│   └── libserialport.so
└── x86_64
    └── libserialport.so
```

## Download

Pre-built libraries: [libserialport-android.zip](https://github.com/jpnurmi/dart_serial_port/wiki/libserialport-android.zip)

#### Build Logs:
- [[armv7a-linux-androideabi]]
- [[aarch64-linux-android]]
- [[x86_64-linux-android]]
- [[i686-linux-android]]
