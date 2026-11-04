# Published component licences

Build commit: 89ad71d7a79360b96ccf3e7280847888bc12e341

## dev.streamybox.launcher.debug

GPL-3.0, Apache-2.0, OFL-1.1

launcher/LICENSE and README: Arc/FLauncher provenance; Kotlin stdlib Apache-2.0; Inter font OFL-1.1; no native dependencies

[Corresponding source for APK 10037](release/dev.streamybox.launcher.debug-89ad71d7a79360b96ccf3e7280847888bc12e341.tar.gz)

[Corresponding source for APK 10036](release/dev.streamybox.launcher.debug-5cfe4289c58080ac9c8b4cf2c625b29c3aaaf099.tar.gz)

## dev.streamybox.settings

Streamybox-owned (all rights reserved), third-party: Apache-2.0

releaseRuntimeClasspath: Kotlin stdlib and ZXing; design/screensaver/contracts project code; no vendored native code or GPL/LGPL/AGPL dependencies

## dev.streamybox.keyboard

Streamybox-owned (all rights reserved), third-party: Apache-2.0

releaseRuntimeClasspath: Kotlin stdlib and project design/contracts; no native or GPL/LGPL/AGPL dependencies

## dev.streamybox.profiles

Streamybox-owned (all rights reserved), third-party: Apache-2.0

releaseRuntimeClasspath: Kotlin stdlib and project core/contracts/design; no native or GPL/LGPL/AGPL dependencies

## dev.streamybox.remote

Streamybox-owned (all rights reserved), third-party: Apache-2.0, MIT, OFL-1.1

releaseRuntimeClasspath: Kotlin stdlib, JmDNS 3.6.2, ZXing 3.5.3 and project design/contracts; web assets: vendored web-haptics 0.0.6 (MIT) and an Inter 4.001 subset (OFL-1.1, licence text packaged as assets/fonts/Inter-OFL.txt); no native or GPL/LGPL/AGPL dependencies

## dev.streamybox.store

Streamybox-owned (all rights reserved), third-party: Apache-2.0, MIT

releaseRuntimeClasspath: F-Droid index/download libraries (Apache, not client GPL), apksig, Kotlin serialization/coroutines/stdlib, Ktor, OkHttp/Okio Apache; kotlin-logging Apache; SLF4J MIT; no vendored native or GPL/LGPL/AGPL dependencies

## dev.streamybox.diag

Streamybox-owned (all rights reserved), third-party: Apache-2.0

releaseRuntimeClasspath: AndroidX Media3/collection/annotation, Kotlin and Guava/listenablefuture Apache; no vendored native or GPL/LGPL/AGPL dependencies

## dev.streamybox.player

GPL-3.0-or-later, GPL-2.0-or-later, LGPL-2.1-or-later, Apache-2.0, MIT, ISC, BSD-2-Clause, FTL, Zlib, curl

device/rock4d/player/NOTICE.md and native-sources.json: mpv ad5877e (GPL-2.0+), FFmpeg 16efe69 --enable-gpl --enable-version3 (GPL-3.0+), libplacebo 275f7de (LGPL-2.1+) with 4 submodules, libass/dav1d/FreeType, 8 sha256-pinned release tarballs, 5 patches (incl. spdif muxer and IEC 61937 HBR), NDK r27.1; scripts/lib/source-archive.py ships them in third_party/ and rebuilds the APK byte-identical (dex, resources, every lib/*.so from the pinned libmpv AAR)

[Corresponding source for APK 10037](release/dev.streamybox.player-89ad71d7a79360b96ccf3e7280847888bc12e341.tar.gz)

[Corresponding source for APK 10036](release/dev.streamybox.player-5cfe4289c58080ac9c8b4cf2c625b29c3aaaf099.tar.gz)

## Streamybox OS 1.7.0

GPL/LGPL parts (AirPlay, FFmpeg, launcher, kernel modules, device tree) and upstream sources: [streamybox-os-1.7.0-source.tar.gz](https://github.com/tildoescode/streamybox-updates/releases/download/os-1.7.0/streamybox-os-1.7.0-source.tar.gz) (SHA-256 13281498d0f266a5babe21b870c108afc435182f605ba2d56d1cd9761afc4f28)

Streamybox original code: copyright Streamybox contributors, all rights reserved (no open-source licence granted). Third-party notices and licence texts are in licences/.

Withheld: dev.streamybox.airplay. Installed copies are retained.
