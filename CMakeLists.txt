cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(dng_sdk_linux VERSION 1.7.1 LANGUAGES CXX C)

set(CMAKE_OSX_ARCHITECTURES "arm64")

add_subdirectory(${CMAKE_SOURCE_DIR}/xmp/toolkit/build)
add_subdirectory(${CMAKE_SOURCE_DIR}/libjxl)
add_subdirectory(${CMAKE_SOURCE_DIR}/dng_sdk)

add_dependencies(dng_validate XMPCoreStatic XMPFilesStatic jxl)

include(InstallRequiredSystemLibraries)
set(CPACK_PACKAGE_VERSION_MAJOR "${dng_sdk_linux_VERSION_MAJOR}")
set(CPACK_PACKAGE_VERSION_MINOR "${dng_sdk_linux_VERSION_MINOR}")
set(CPACK_PACKAGE_VERSION_PATCH "${dng_sdk_linux_VERSION_PATCH}")
set(CPACK_SOURCE_GENERATOR "TGZ")
include(CPack)