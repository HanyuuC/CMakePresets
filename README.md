# CMakePresets 预设集

本仓库维护 `third_party` 各第三方库的 CMake 预设，统一预设名称、构建类型后缀、安装目录与 Android 交叉编译参数，使各库可以用同名预设配置与构建。

## 文件组织

- `CMakePresets_template.json`：预设模板，`displayName` 保留 `<lib_name>` 占位符；用于为各库提供统一的框架，各库可基于模板进行特有的修改；
- `<库名>/CMakePresets.json`：该库预设的源文件，所有修改在此进行；
- `third_party/<库源码目录>/CMakePresets.json`：源文件的副本，CMake 构建时读取。

每个库在本仓库有一个对应目录存放预设源文件；由于 CMake 只读取与顶层 `CMakeLists.txt` 同目录的 `CMakePresets.json`，另拷贝一份构建所需的副本到库的构建目录下。源文件集中在本仓库统一维护，修改后复制到副本，副本不单独编辑。

`<库名>/CMakePresets.json` 由模板复制后按库调整，结构与模板一致，差异体现在库特有 cacheVariables 与安装目录。模板文件不参与构建。

## 预设结构

每个预设文件使用 version 8，要求 CMake 3.25 及以上。配置预设分本机与 Android 两组，每组由隐藏基座派生可见的 Debug 与 Release 变体。

| 预设 | 可见性 | 继承 | 内容 |
| --- | --- | --- | --- |
| `base` | 隐藏 | 无 | `binaryDir`、PIC、构建类型后缀、库特有开关 |
| `native` | 隐藏 | `base` | native 安装目录 |
| `native-debug` | 可见 | `native` | `CMAKE_BUILD_TYPE=Debug` |
| `native-release` | 可见 | `native` | `CMAKE_BUILD_TYPE=Release` |
| `android-arm64` | 隐藏 | `base` | Ninja 生成器、NDK toolchain、ABI 与平台参数 |
| `android-arm64-debug` | 可见 | `android-arm64` | `CMAKE_BUILD_TYPE=RelWithDebInfo` |
| `android-arm64-release` | 可见 | `android-arm64` | `CMAKE_BUILD_TYPE=Release` |

`base` 将 `binaryDir` 设为 `${sourceDir}/out/build/${presetName}`，并为 Debug、RelWithDebInfo、MinSizeRel、Release 分别设置后缀 `d`、`rd`、`ms` 与空后缀。

每个可见配置同时具有同名的 buildPreset，以及依次执行 configure 与 build 的 workflowPreset。

## 安装目录

安装目录由平台与 ABI 决定，与构建配置无关。

| 预设 | 安装目录 |
| --- | --- |
| `native` | `${sourceDir}/out/install/native`，库可删除 `installDir` 改用系统默认前缀 |
| `android-arm64` | `${sourceDir}/out/install/android-arm64` |

对于小体量库，如spdlog、sophus等，不设置 `installDir` ，使得 CMake 使用默认 `CMAKE_INSTALL_PREFIX`，语义是安装到系统目录：Windows 为 `C:/Program Files/<项目名>`，Unix 为 `/usr/local`。

使用方只需一个安装路径即可同时链接 Debug 与 Release，因为两种配置的产物位于同一目录并以文件名后缀区分。

## Android 交叉编译

Android 预设的公共参数：

| 变量 | 取值 |
| --- | --- |
| `toolchainFile` | `$env{ANDROID_NDK}/build/cmake/android.toolchain.cmake` |
| `CMAKE_MAKE_PROGRAM` | `$env{ANDROID_HOME}/cmake/4.1.0/bin/ninja.exe` |
| `ANDROID_ABI` | `arm64-v8a` |
| `ANDROID_PLATFORM` | `android-30` |
| `ANDROID_STL` | `c++_shared` |

`ANDROID_NDK` 、`ANDROID_HOME` 取自环境变量，需在配置前设置：
- `ANDROID_NDK` 指向 NDK 根目录，提供 toolchain 文件；
- `ANDROID_HOME` 指向 SDK 根目录，提供 Ninja 4.1.0。

## 构建与安装

在库的源码目录中执行：

```bash
# 本机构建
cmake --preset native-release
cmake --build --preset native-release
cmake --install out/build/native-release --config Release

# 或用 workflow 一次完成 configure 与 build
cmake --workflow --preset native-release

# Android 构建
export ANDROID_NDK=/path/to/ndk
export ANDROID_HOME=/path/to/sdk
cmake --preset android-arm64-release
cmake --build --preset android-arm64-release
```

多配置生成器安装时需要 `--config` 指定构建类型；Ninja 单配置生成器可省略。

## CMakePresets维护流程

1. 在本仓库 `<库名>/CMakePresets.json` 中修改预设。
2. 将修改后的文件复制到该库在 `third_party` 中的 CMake 源目录。
3. 副本内容与源文件保持一致，不在 `third_party` 目录内直接修改，后续同步会覆盖。

新增库时，复制 `CMakePresets_template.json` 为 `<库名>/CMakePresets.json`，替换 `displayName` 中的 `<lib_name>`，补充库特有 cacheVariables 或者进行其他特有的调整，再复制到 `third_party` 中对应库目录。模板的 `native` 预设带 `installDir`，库需要安装到系统目录时删除该字段。
