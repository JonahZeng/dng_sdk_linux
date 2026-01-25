cmake_minimum_required(VERSION 3.10)

add_subdirectory(${CMAKE_SOURCE_DIR}/xmp/toolkit/build)
add_subdirectory(${CMAKE_SOURCE_DIR}/libjxl)
add_subdirectory(${CMAKE_SOURCE_DIR}/dng_sdk)

add_dependencies(dng_validate XMPCoreStatic XMPFilesStatic)