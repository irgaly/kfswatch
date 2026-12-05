# v1.5.2 - 2026/12/05 JST

#### Fix

* fix: open error with socket or pipe inside watching directory (macOS,
  iOS) [#206](https://github.com/irgaly/kfswatch/pull/206)
* fix: Linux, Windows: FileWatcher.close(): handle dispose on
  watchingThread [#208](https://github.com/irgaly/kfswatch/pull/208)

# v1.5.1 - 2026/11/21 JST

#### Fix

* fix: file removal race condition error on macOS and iOS
  platforms [#202](https://github.com/irgaly/kfswatch/pull/202)

# v1.5.0 - 2026/10/11 JST

#### Changes

* remove support: watchosX64, tvosX64, macosX64,
  iosX64 [#178](https://github.com/irgaly/kfswatch/pull/178)

#### Maintenance

* update kotlin to v2.4.21 [#194](https://github.com/irgaly/kfswatch/pull/194)
* update AGP 9.0.0, migrate Android Multiplatform Library
  Plugin [#169](https://github.com/irgaly/kfswatch/pull/169)

# v1.4.0 - 2025/10/18 JST

#### Maintenance

* Update: kotest v6.0.4, Kotlin v2.2.0, Android minSdk =
  26 [#155](https://github.com/irgaly/kfswatch/pull/155)

# v1.3.1 - 2025/08/10 JST

#### Fix

* Fix: SensitivityWatchEventModifier crash on Linux JVM [#139](https://github.com/irgaly/kfswatch/pull/139)

# v1.3.0 - 2024/07/21 JST

#### Improvement

* Support wasmJs target [#89](https://github.com/irgaly/kfswatch/pull/89)

# v1.2.0 - 2024/06/08 JST

#### Improvement

* Support watchosDeviceArm64 target [#76](https://github.com/irgaly/kfswatch/pull/76)
* Support linuxArm64 target [#78](https://github.com/irgaly/kfswatch/pull/78)

#### Maintenance

* CI: Run Arm64 Test on macOS [#77](https://github.com/irgaly/kfswatch/pull/77)

# v1.1.0 - 2024/06/02 JST

#### Maintenance

* Kotlin 2.0.0, Gradle 8.8, Kotest 5.9.0 [#73](https://github.com/irgaly/kfswatch/pull/73)

# v1.0.0 - 2023/09/06 JST

#### Fix

* fix PlatformPath to internal [#34](https://github.com/irgaly/kfswatch/pull/34)

#### Maintenance

* Update Kotlin 1.9.10
    * Kotlin 1.9 + Compose Compiler 1.5.0 [#37](https://github.com/irgaly/kfswatch/pull/37)
    * Update Kotlin 1.9.10 [#48](https://github.com/irgaly/kfswatch/pull/48)
* Update Gradle 8.3
    * chore(deps): update dependency gradle to v8.1.1 [#24](https://github.com/irgaly/kfswatch/pull/24)
    * chore(deps): update dependency gradle to v8.2 [#35](https://github.com/irgaly/kfswatch/pull/35)
    * chore(deps): update dependency gradle to v8.3 [#39](https://github.com/irgaly/kfswatch/pull/39)
* Update AGP 8.1.1
    * fix(deps): update dependency com.android.tools.build:gradle to v8 [#27](https://github.com/irgaly/kfswatch/pull/27)
    * Update AGP v8.1.1 [#44](https://github.com/irgaly/kfswatch/pull/44)
* Use KMP Default Hierarchy
    * use Kotlin targetHierarchy.default() [#49](https://github.com/irgaly/kfswatch/pull/49)

# v0.9.0 - 2023/03/24 JST

* initial release
