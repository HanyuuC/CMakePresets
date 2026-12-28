# 文件：CMakeLists.txt
# 说明：fastddsgen 预编译 deb 打包配置工程，仅用于生成 CPackConfig.cmake，
#       将 fastddsgen.jar 与包装脚本打成独立 deb，不参与业务代码编译。
# 用法：cmake -S . -B build
#       cmake --build build --target package
# 产物位于 out/ 目录

cmake_minimum_required(VERSION 3.25)
project(fastddsgen VERSION 4.3.0 LANGUAGES NONE)

install(FILES "${CMAKE_CURRENT_LIST_DIR}/fastddsgen.jar" DESTINATION lib/fastddsgen)
install(PROGRAMS "${CMAKE_CURRENT_LIST_DIR}/bin/fastddsgen" DESTINATION bin)

# 包元信息：包名与版本由 project() 推导，DEB 必需字段显式指定
set(CPACK_GENERATOR "DEB")
set(CPACK_PACKAGING_INSTALL_PREFIX "/usr/local")
set(CPACK_DEBIAN_PACKAGE_RELEASE "1")
set(CPACK_DEBIAN_PACKAGE_ARCHITECTURE "all") # 适合所有架构
set(CPACK_DEBIAN_FILE_NAME DEB-DEFAULT)   # 按 Debian 规则生成文件名
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "hanyu")
set(CPACK_PACKAGE_CONTACT "hanyu")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "fastddsgen ${PROJECT_VERSION}")
set(CPACK_PACKAGE_DESCRIPTION "fastddsgen ${PROJECT_VERSION} IDL code generator")
set(CPACK_PACKAGE_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/out")

# 运行依赖 Java 17；仅运行 jar 使用 JRE headless
set(CPACK_DEBIAN_PACKAGE_DEPENDS "openjdk-17-jre-headless")

include(CPack)
