# build dng sdk 1.7.1 on ubuntu
Have been test on ubuntu 22.04(AMD64), g++9.4.0 with cmake 3.31.8;
here are the cmake configure args:
```json
{
    "cmake.buildDirectory": "${workspaceFolder}/build",
    "cmake.generator": "Unix Makefiles",
    "cmake.configureArgs": [
        // xml sdk
        "-DCMAKE_CL_64=ON",
        "-DXMP_CMAKEFOLDER_NAME=cmake_build",
        "-DXMP_BUILD_STATIC=ON",
        "-DCMAKE_LIBCPP=OFF",
        "-Wno-dev",
        // libjxl
        "-DBUILD_TESTING=OFF",
        "-DBUILD_SHARED_LIBS=OFF",
        "-DJPEGXL_ENABLE_FUZZERS=OFF",
        "-DJPEGXL_ENABLE_EXAMPLES=OFF",
        "-DJPEGXL_ENABLE_SJPEG=OFF",
        "-DJPEGXL_ENABLE_OPENEXR=OFF",
        "-DJPEGXL_BUNDLE_LIBPNG=OFF",
        "-DJPEGXL_ENABLE_DOXYGEN=OFF",
        "-DJPEGXL_ENABLE_JPEGLI=OFF",
        "-DJPEGXL_ENABLE_JPEGLI_LIBJPEG=OFF",
        "-DJPEGXL_INSTALL_JPEGLI_LIBJPEG=OFF",
        "-DJPEGXL_ENABLE_JNI=OFF",
        "-DJPEGXL_ENABLE_DOXYGEN=OFF",
        "-DJPEGXL_ENABLE_MANPAGES=OFF",
        "-DJPEGXL_ENABLE_BENCHMARKS=OFF",
        "-DJPEGXL_ENABLE_EXAMPLES=OFF",
        "-DJPEGXL_ENABLE_SKCMS=ON",
        "-DJPEGXL_ENABLE_VIEWERS=OFF",
        "-DJPEGXL_ENABLE_TCMALLOC=OFF",
        "-DJPEGXL_ENABLE_COVERAGE=OFF",
        "-DJPEGXL_FORCE_SYSTEM_BROTLI=OFF",
        "-DJPEGXL_FORCE_SYSTEM_HWY=OFF",
        "-DJPEGXL_FORCE_SYSTEM_LCMS2=OFF",
        "-DJPEGXL_ENABLE_BENCHMARK=OFF",
        "-DJPEGXL_ENABLE_TOOLS=OFF"
    ]
}
```
# component
dng sdk本身源码自带了dng/jpeg，额外依赖xmp/libjxl；

## xmp
下载：https://github.com/adobe/XMP-Toolkit-SDK/archive/refs/tags/v2025.03.tar.gz
依赖expat 2.5.0: https://github.com/libexpat/libexpat/releases/download/R_2_5_0/expat-2.5.0.tar.gz
依赖zlib 1.2.13：https://github.com/madler/zlib/releases/download/v1.2.13/zlib-1.2.13.tar.gz

## libjxl
下载 0.11.1 ：https://github.com/libjxl/libjxl/archive/refs/tags/v0.11.1.tar.gz
解压之后修改dep.sh：
```shell
  # Sources downloaded from a tarball.
  # download_github testdata libjxl/testdata
  download_github third_party/brotli google/brotli
  # download_github third_party/googletest google/googletest
  download_github third_party/highway google/highway
  # download_github third_party/sjpeg webmproject/sjpeg
  download_github third_party/skcms \
    "https://skia.googlesource.com/skcms/+archive/"
  # download_github third_party/zlib madler/zlib
  # download_github third_party/libpng glennrp/libpng
  # download_github third_party/libjpeg-turbo libjpeg-turbo/libjpeg-turbo
```
运行dep.sh.
