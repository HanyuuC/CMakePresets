# 文件：CMakeLists.txt
# 说明：Fast-DDS 预编译 deb 打包配置工程，仅用于生成 CPackConfig.cmake，
#       将 fastdds 与 foonathan_memory 构建目录的安装结果合并为单个 deb，不参与业务代码编译。
# 用法：在本目录执行：
#       cmake --preset linux-pack
# 再次执行：
#       cmake --build out/build/linux-pack --target package

# 产物位于 out/ 目录

cmake_minimum_required(VERSION 3.25)
project(fastdds VERSION 3.6.2 LANGUAGES NONE)

# 包元信息：包名与版本由 project() 推导，DEB 必需字段显式指定
set(CPACK_GENERATOR "DEB")
set(CPACK_PACKAGING_INSTALL_PREFIX "${CMAKE_INSTALL_PREFIX}")  # 复用 configure preset 的 installDir
# Debian 包修订号，默认从1开始，用于区分同一版本的不同依赖、维护脚本、安装路径等打包配置
set(CPACK_DEBIAN_PACKAGE_RELEASE "1")
set(CPACK_DEBIAN_PACKAGE_ARCHITECTURE "arm64")
set(CPACK_DEBIAN_FILE_NAME DEB-DEFAULT)   # 按 Debian 规则生成文件名
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "hanyu")
set(CPACK_PACKAGE_CONTACT "hanyu")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "eProsima Fast DDS ${PROJECT_VERSION}")
set(CPACK_PACKAGE_DESCRIPTION "eProsima Fast DDS ${PROJECT_VERSION} prebuilt runtime and development files")

# 输出到当前cmakelists目录
set(CPACK_PACKAGE_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/out/")

# 依赖：由 dpkg-shlibdeps 扫描 ELF 自动生成带版本下界的库依赖，再合并手工声明的非 ELF 依赖
set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
set(CPACK_DEBIAN_PACKAGE_DEPENDS "python3, python3-psutil")  # 手工声明：fastdds CLI 脚本需要

# 各工程构建目录按本文件位置解析，避免依赖仓库绝对路径
get_filename_component(LIBS_CPP_DIR "${CMAKE_CURRENT_LIST_DIR}/../.." ABSOLUTE)
# 每项依次为构建目录、project() 声明的工程名、安装组件（ALL 表示全部组件）、相对安装前缀的子目录
set(CPACK_INSTALL_CMAKE_PROJECTS
  "${LIBS_CPP_DIR}/third_party_withgit/Fast-DDS/out/build/linux-pack;fastdds;ALL;/"
  "${LIBS_CPP_DIR}/third_party/memory-0.7-3/build;FOONATHAN_MEMORY;ALL;/"  # 工程名为大写
)

include(CPack)
