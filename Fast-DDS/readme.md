# Fast-DDS 打包目录

- `CMakeLists.txt`：Fast-DDS 的 deb 打包工程，合并 Fast-DDS 与 foonathan_memory 的构建产物生成安装包。
- `fastddsgen/`：fastddsgen 的独立 deb 打包工程。
- `CMakePresets.json`：Fast-DDS 构建预设，其中 `linux-pack` 用于打包构建，并被 Fast-DDS 打包工程复用。

Fast-DDS、Fast CDR 和 foonathan_memory 统一安装到 `/opt/fastdds-3.6.2`，不使用默认的 `/usr/local`；fastddsgen 独立包安装到 `/usr/local`。

## 构建打包

先构建并安装 foonathan_memory，然后构建 fastdds，最后回到本目录生成 deb。

构建并安装 foonathan_memory，在foonathan_memory的独立工程目录执行：
```bash
cmake --workflow --preset linux-pack
sudo cmake --install out/build/linux-pack
```

构建 fastdds，在fastdds的独立工程目录执行：
```bash
cd ../../third_party_withgit/Fast-DDS
cmake --workflow --preset linux-pack
```

最后执行打包，在本目录执行：
```bash
cmake --preset linux-pack
cmake --build out/build/linux-pack --target package
```

fastddsgen 单独打包，在fastddsgen目录执行：

```bash
cmake -B build
cmake --build build --target package
```
