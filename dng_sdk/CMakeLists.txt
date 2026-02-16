cmake_minimum_required(VERSION 3.16)
project(dng_sdk LANGUAGES C CXX)

set(DNG_ROOT ${CMAKE_SOURCE_DIR})
set(DNG_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/source)
set(LIBJPEG_DIR ${CMAKE_SOURCE_DIR}/libjpeg)

file(GLOB_RECURSE DNG_SOURCES CONFIGURE_DEPENDS ${DNG_SRC_DIR}/*.cpp ${DNG_SRC_DIR}/*.c)
set(LIBJPEG_SOURCES 
    ${LIBJPEG_DIR}/jaricom.c
    ${LIBJPEG_DIR}/jutils.c
    ${LIBJPEG_DIR}/jcapimin.c
    ${LIBJPEG_DIR}/jcapistd.c
    ${LIBJPEG_DIR}/jcarith.c
    ${LIBJPEG_DIR}/jccoefct.c
    ${LIBJPEG_DIR}/jccolor.c
    ${LIBJPEG_DIR}/jcdctmgr.c
    ${LIBJPEG_DIR}/jchuff.c
    ${LIBJPEG_DIR}/jcinit.c
    ${LIBJPEG_DIR}/jcmainct.c
    ${LIBJPEG_DIR}/jcmarker.c
    ${LIBJPEG_DIR}/jcmaster.c
    ${LIBJPEG_DIR}/jcomapi.c
    ${LIBJPEG_DIR}/jcparam.c
    ${LIBJPEG_DIR}/jcprepct.c
    ${LIBJPEG_DIR}/jcsample.c
    ${LIBJPEG_DIR}/jctrans.c
    ${LIBJPEG_DIR}/jdapimin.c
    ${LIBJPEG_DIR}/jdapistd.c
    ${LIBJPEG_DIR}/jdarith.c
    ${LIBJPEG_DIR}/jdatadst.c
    ${LIBJPEG_DIR}/jdatasrc.c
    ${LIBJPEG_DIR}/jdcoefct.c
    ${LIBJPEG_DIR}/jdcolor.c
    ${LIBJPEG_DIR}/jddctmgr.c
    ${LIBJPEG_DIR}/jdhuff.c
    ${LIBJPEG_DIR}/jdinput.c
    ${LIBJPEG_DIR}/jdmainct.c
    ${LIBJPEG_DIR}/jdmarker.c
    ${LIBJPEG_DIR}/jdmaster.c
    ${LIBJPEG_DIR}/jdmerge.c
    ${LIBJPEG_DIR}/jdpostct.c
    ${LIBJPEG_DIR}/jdsample.c
    ${LIBJPEG_DIR}/jdtrans.c
    ${LIBJPEG_DIR}/jerror.c
    ${LIBJPEG_DIR}/jfdctflt.c
    ${LIBJPEG_DIR}/jfdctfst.c
    ${LIBJPEG_DIR}/jfdctint.c
    ${LIBJPEG_DIR}/jidctflt.c
    ${LIBJPEG_DIR}/jidctfst.c
    ${LIBJPEG_DIR}/jidctint.c
    ${LIBJPEG_DIR}/jmemmgr.c
    ${LIBJPEG_DIR}/jmemnobs.c
    ${LIBJPEG_DIR}/jquant1.c
    ${LIBJPEG_DIR}/jquant2.c
)

# Combined target sources
set(DNG_VALIDATE_SOURCES ${DNG_SOURCES} ${LIBJPEG_SOURCES})

add_executable(dng_validate ${DNG_VALIDATE_SOURCES})

target_include_directories(dng_validate PRIVATE
	${DNG_SRC_DIR}
	# ${CMAKE_SOURCE_DIR}/libjxl/libjxl/lib/include
	# ${CMAKE_SOURCE_DIR}/libjxl/client_projects/include
	# ${CMAKE_SOURCE_DIR}/xmp/toolkit/public/include
	# ${CMAKE_SOURCE_DIR}/xmp/toolkit/third-party/zlib
	${LIBJPEG_DIR}
)

# Language and standard
target_compile_features(dng_validate PRIVATE cxx_std_17)
set_target_properties(dng_validate PROPERTIES CXX_EXTENSIONS OFF)

# Preprocessor definitions from VS property sheets
target_compile_definitions(dng_validate PRIVATE
	_CONSOLE
	BIB_MULTI_THREAD=1
	qDNGValidate=1
	qDNGUseLibJPEG=1
	qDNGValidateTarget=1
)
if(MSVC)
    target_compile_definitions(dng_validate PRIVATE 
    "$<$<CONFIG:Debug>:qDNGDebug=1;_DEBUG;>$<$<CONFIG:Release>:qDNGDebug=0;NDEBUG;>"
    "qWinOS=1"
    "qLinux=0"
    "qMacOS=0"
    "qVisualC=1"
    "qAndroid=0"
    "qiPhone=0"
    "qWeb=0"
    "_CRT_SECURE_NO_DEPRECATE")
elseif(UNIX AND NOT APPLE)
    if(CMAKE_BUILD_TYPE MATCHES Debug)
	    target_compile_definitions(dng_validate PRIVATE qDNGDebug=1 _DEBUG qLinux=1 qWinOS=0 qMacOS=0 qVisualC=0 qAndroid=0 qiPhone=0 qWeb=0)
    else()
	    target_compile_definitions(dng_validate PRIVATE qDNGDebug=0 NDEBUG qLinux=1 qWinOS=0 qMacOS=0 qVisualC=0 qAndroid=0 qiPhone=0 qWeb=0)
    endif()
elseif(APPLE)
    if(CMAKE_BUILD_TYPE MATCHES Debug)
        target_compile_definitions(dng_validate PRIVATE qDNGDebug=1 _DEBUG qMacOS=1 qWinOS=0 qLinux=0 qVisualC=0 qAndroid=0 qiPhone=0 qWeb=0)
    else()
        target_compile_definitions(dng_validate PRIVATE qDNGDebug=0 NDEBUG qMacOS=1 qWinOS=0 qLinux=0 qVisualC=0 qAndroid=0 qiPhone=0 qWeb=0)
    endif()
endif(MSVC)

if(MSVC)
    target_compile_definitions(dng_validate PRIVATE WIN32)
endif()
if((CMAKE_SIZEOF_VOID_P EQUAL 8) AND (MSVC))
	target_compile_definitions(dng_validate PRIVATE WIN64)
endif()

# Warnings as errors mapping (approximate)
if(MSVC)
	target_compile_options(dng_validate PRIVATE /W3)
else()
	target_compile_options(dng_validate PRIVATE -Wall -Wextra -Wno-unused-parameter)
endif()

set(XMPROOT_DIR ${CMAKE_SOURCE_DIR}/xmp/toolkit)
target_include_directories(dng_validate PRIVATE ${XMPROOT_DIR}/public/include)
target_include_directories(dng_validate PRIVATE ${XMPROOT_DIR}/third-party/zlib)
target_include_directories(dng_validate PRIVATE ${XMPROOT_DIR}/third-party/expat/public/lib)
if(APPLE)
target_link_libraries(dng_validate
    PRIVATE
        "-framework CoreFoundation"
        "-framework CoreServices"
        "-framework Carbon"
)
endif()

target_link_libraries(dng_validate PRIVATE XMPCoreStatic XMPFilesStatic)
target_link_libraries(dng_validate PRIVATE jxl jxl_export jxl_threads)

# Link common libs
find_package(Threads REQUIRED)
target_link_libraries(dng_validate PRIVATE Threads::Threads)

# Install rules (optional)
install(TARGETS dng_validate RUNTIME DESTINATION bin)

