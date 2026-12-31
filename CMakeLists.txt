# Copyright (C) 2026 VideoLAN
# SPDX-License-Identifier: LGPL-2.1-or-later

cmake_minimum_required(VERSION 3.21)

# clang-cl with Ninja can pick llvm-rc and then miss mt.exe. Find a
# manifest tool before project() so the compiler ABI check can link.
if(WIN32 AND (NOT CMAKE_MT OR CMAKE_MT MATCHES "NOTFOUND"))
    find_program(BLURAY_MT_TOOL
        NAMES mt llvm-mt
        HINTS
            "$ENV{WindowsSdkVerBinPath}/x64"
            "$ENV{WindowsSdkVerBinPath}/x86"
            "$ENV{WindowsSdkVerBinPath}"
            "$ENV{WindowsSdkBinPath}/x64"
            "$ENV{WindowsSdkBinPath}/x86"
            "$ENV{WindowsSdkBinPath}")
    if(BLURAY_MT_TOOL)
        set(CMAKE_MT "${BLURAY_MT_TOOL}" CACHE FILEPATH "Windows manifest tool" FORCE)
    endif()
endif()

project(libbluray
    VERSION 1.5.2
    DESCRIPTION "Blu-ray Disc playback library"
    LANGUAGES C)

include(CheckCCompilerFlag)
include(CheckCXXCompilerFlag)
include(CheckFunctionExists)
include(CheckIncludeFile)
include(CheckLanguage)
include(CheckSymbolExists)
include(GNUInstallDirs)

check_language(CXX)
if(CMAKE_CXX_COMPILER)
    enable_language(CXX)
endif()

option(BUILD_SHARED_LIBS "Build libbluray as a shared library" ON)
option(BLURAY_BUILD_STATIC "Also build a static libbluray library" ON)
option(BLURAY_BUILD_TOOLS "Build libbluray CLI tools" ON)
option(BLURAY_BUILD_EXAMPLES "Build libbluray examples" OFF)
option(BLURAY_BUILD_DEVTOOLS "Build libbluray development tools" OFF)
option(BLURAY_ENABLE_FREETYPE "Use FreeType for font rendering" ON)
option(BLURAY_ENABLE_FONTCONFIG "Use Fontconfig for system fonts" ON)
option(BLURAY_ENABLE_LIBXML2 "Use libxml2 for metadata parsing" ON)
set(BLURAY_JDK_HOME "" CACHE PATH "Path to the JDK")
set(BLURAY_EXPECTED_ARCH "" CACHE STRING "Expected target architecture: x86 or x64")

set(LIBBLURAY_SOVERSION 4)

if(BLURAY_EXPECTED_ARCH STREQUAL "x64" AND NOT CMAKE_SIZEOF_VOID_P EQUAL 8)
    message(FATAL_ERROR "This preset expects an x64 toolchain. Use the matching Visual Studio x64 environment.")
endif()
if(BLURAY_EXPECTED_ARCH STREQUAL "x86" AND NOT CMAKE_SIZEOF_VOID_P EQUAL 4)
    message(FATAL_ERROR "This preset expects an x86 toolchain. Use the matching Visual Studio x86 environment.")
endif()

#
# Latest C / C++ language standards
#

function(bluray_check_flag lang flag result_var)
    string(MAKE_C_IDENTIFIER "BLURAY_${lang}_${flag}" cache_name)
    if(lang STREQUAL "C")
        check_c_compiler_flag("${flag}" ${cache_name})
    else()
        check_cxx_compiler_flag("${flag}" ${cache_name})
    endif()
    set(${result_var} "${${cache_name}}" PARENT_SCOPE)
endfunction()

function(bluray_select_std_flag lang out_var)
    if(MSVC)
        if(lang STREQUAL "C")
            set(candidates /std:clatest /std:c23 /std:c17 /std:c11)
        else()
            set(candidates /std:c++latest /std:c++23 /std:c++20 /std:c++17)
        endif()
    else()
        if(lang STREQUAL "C")
            set(candidates -std=c2y -std=c23 -std=c2x -std=c17 -std=c11)
        else()
            set(candidates -std=c++26 -std=c++2c -std=c++23 -std=c++20 -std=c++17)
        endif()
    endif()

    foreach(flag IN LISTS candidates)
        bluray_check_flag(${lang} "${flag}" supported)
        if(supported)
            set(${out_var} "${flag}" PARENT_SCOPE)
            return()
        endif()
    endforeach()

    message(FATAL_ERROR "No supported ${lang} language standard flag found")
endfunction()

bluray_select_std_flag(C BLURAY_C_STD_FLAG)
message(STATUS "libbluray C standard flag: ${BLURAY_C_STD_FLAG}")

if(CMAKE_CXX_COMPILER)
    bluray_select_std_flag(CXX BLURAY_CXX_STD_FLAG)
    message(STATUS "libbluray C++ standard flag: ${BLURAY_CXX_STD_FLAG}")
endif()

#
# config.h
#

check_include_file(dirent.h HAVE_DIRENT_H)
check_include_file(dlfcn.h HAVE_DLFCN_H)
check_include_file(fcntl.h HAVE_FCNTL_H)
check_include_file(mntent.h HAVE_MNTENT_H)
check_include_file(strings.h HAVE_STRINGS_H)
check_include_file(sys/time.h HAVE_SYS_TIME_H)
check_include_file(unistd.h HAVE_UNISTD_H)

if(WIN32)
    set(HAVE_PTHREAD_H FALSE)
else()
    check_include_file(pthread.h HAVE_PTHREAD_H)
    check_function_exists(dladdr HAVE_DLADDR)
    check_symbol_exists(getfsstat "sys/types.h;sys/mount.h" HAVE_GETFSSTAT)
    check_symbol_exists(getvfsstat "sys/statvfs.h" HAVE_GETVFSSTAT)
endif()

if(NOT WIN32)
    find_package(Threads REQUIRED)
endif()

if(MSVC)
    set(CMAKE_FIND_LIBRARY_SUFFIXES .lib)
endif()

set(HAVE_FT2 FALSE)
if(BLURAY_ENABLE_FREETYPE)
    find_package(Freetype)
    if(Freetype_FOUND)
        set(HAVE_FT2 TRUE)
    endif()
endif()

set(HAVE_FONTCONFIG FALSE)
if(BLURAY_ENABLE_FONTCONFIG AND HAVE_FT2 AND NOT WIN32)
    find_package(Fontconfig)
    if(Fontconfig_FOUND)
        set(HAVE_FONTCONFIG TRUE)
    endif()
endif()

set(HAVE_LIBXML2 FALSE)
if(BLURAY_ENABLE_LIBXML2)
    find_package(LibXml2)
    if(LIBXML2_FOUND)
        set(HAVE_LIBXML2 TRUE)
    endif()
endif()

if(CMAKE_SIZEOF_VOID_P EQUAL 8)
    if(CMAKE_SYSTEM_PROCESSOR MATCHES "ARM64|aarch64|arm64")
        set(BLURAY_JAVA_ARCH "aarch64")
    else()
        set(BLURAY_JAVA_ARCH "amd64")
    endif()
else()
    set(BLURAY_JAVA_ARCH "i386")
endif()

set(BLURAY_WIN32_WINNT "0x0502")
set(BLURAY_WIN32_IE "0x0501")

configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/config.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/config.h
    @ONLY)

set(BLURAY_VERSION_MAJOR ${PROJECT_VERSION_MAJOR})
set(BLURAY_VERSION_MINOR ${PROJECT_VERSION_MINOR})
set(BLURAY_VERSION_MICRO ${PROJECT_VERSION_PATCH})
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/src/libbluray/bluray-version.h.in
    ${CMAKE_CURRENT_SOURCE_DIR}/src/libbluray/bluray-version.h
    @ONLY)

set(BLURAY_JNI_OS "linux")
if(WIN32)
    set(BLURAY_JNI_OS "win32")
elseif(APPLE)
    set(BLURAY_JNI_OS "darwin")
elseif(CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
    set(BLURAY_JNI_OS "freebsd")
elseif(CMAKE_SYSTEM_NAME STREQUAL "NetBSD")
    set(BLURAY_JNI_OS "netbsd")
elseif(CMAKE_SYSTEM_NAME STREQUAL "OpenBSD")
    set(BLURAY_JNI_OS "openbsd")
elseif(CMAKE_SYSTEM_NAME STREQUAL "SunOS")
    set(BLURAY_JNI_OS "solaris")
endif()

set(BLURAY_INCLUDE_DIRS
    ${CMAKE_CURRENT_BINARY_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/src/libbluray
    ${CMAKE_CURRENT_SOURCE_DIR}/src/libbluray/disc
    ${CMAKE_CURRENT_SOURCE_DIR}/contrib/libudfread/src)

if(BLURAY_JDK_HOME)
    list(APPEND BLURAY_INCLUDE_DIRS
        ${BLURAY_JDK_HOME}/include
        ${BLURAY_JDK_HOME}/include/${BLURAY_JNI_OS})
else()
    list(APPEND BLURAY_INCLUDE_DIRS
        ${CMAKE_CURRENT_SOURCE_DIR}/jni
        ${CMAKE_CURRENT_SOURCE_DIR}/jni/${BLURAY_JNI_OS})
endif()

if(NOT HAVE_UNISTD_H OR WIN32)
    list(APPEND BLURAY_INCLUDE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}/src/compat/include)
endif()

#
# Sources
#

set(LIBBLURAY_SOURCES
    src/libbluray/bluray.c
    src/libbluray/register.c
    src/libbluray/bdj/bdj.c
    src/libbluray/bdj/bdjo_parse.c
    src/libbluray/bdj/native/bdjo.c
    src/libbluray/bdj/native/java_awt_BDFontMetrics.c
    src/libbluray/bdj/native/java_awt_BDGraphics.c
    src/libbluray/bdj/native/org_videolan_Libbluray.c
    src/libbluray/bdj/native/org_videolan_Logger.c
    src/libbluray/bdj/native/register_native.c
    src/libbluray/bdj/native/util.c
    src/libbluray/bdnav/navigation.c
    src/libbluray/bdnav/mpls_parse.c
    src/libbluray/bdnav/meta_parse.c
    src/libbluray/bdnav/extdata_parse.c
    src/libbluray/bdnav/bdmv_parse.c
    src/libbluray/bdnav/sound_parse.c
    src/libbluray/bdnav/uo_mask.c
    src/libbluray/bdnav/bdid_parse.c
    src/libbluray/bdnav/clpi_parse.c
    src/libbluray/bdnav/index_parse.c
    src/libbluray/decoders/textst_decode.c
    src/libbluray/decoders/textst_render.c
    src/libbluray/decoders/pg_decode.c
    src/libbluray/decoders/ig_decode.c
    src/libbluray/decoders/pes_buffer.c
    src/libbluray/decoders/graphics_processor.c
    src/libbluray/decoders/m2ts_demux.c
    src/libbluray/decoders/rle.c
    src/libbluray/decoders/m2ts_filter.c
    src/libbluray/decoders/graphics_controller.c
    src/libbluray/disc/aacs.c
    src/libbluray/disc/bdplus.c
    src/libbluray/disc/dec.c
    src/libbluray/disc/disc.c
    src/libbluray/disc/properties.c
    src/libbluray/disc/udf_fs.c
    src/libbluray/hdmv/mobj_print.c
    src/libbluray/hdmv/mobj_parse.c
    src/libbluray/hdmv/hdmv_vm.c
    src/file/file.c
    src/file/filesystem.c
    src/util/bits.c
    src/util/logging.c
    src/util/refcnt.c
    src/util/time.c
    src/util/array.c
    src/util/mutex.c
    src/util/event_queue.c
    src/util/strutl.c
    contrib/libudfread/src/default_blockinput.c
    contrib/libudfread/src/ecma167.c
    contrib/libudfread/src/udf_fs.c
    contrib/libudfread/src/udf_volume.c
    contrib/libudfread/src/udfread.c)

if(WIN32)
    list(APPEND LIBBLURAY_SOURCES
        src/file/dir_win32.c
        src/file/dirs_win32.c
        src/file/dl_win32.c
        src/file/file_win32.c
        src/file/mount.c)
elseif(APPLE)
    list(APPEND LIBBLURAY_SOURCES
        src/file/dir_posix.c
        src/file/dirs_darwin.c
        src/file/dl_posix.c
        src/file/file_posix.c
        src/file/mount_darwin.c)
else()
    list(APPEND LIBBLURAY_SOURCES
        src/file/dir_posix.c
        src/file/dirs_xdg.c
        src/file/dl_posix.c
        src/file/file_posix.c)
    if(HAVE_GETFSSTAT OR HAVE_GETVFSSTAT)
        list(APPEND LIBBLURAY_SOURCES src/file/mount_getfsstat.c)
    else()
        list(APPEND LIBBLURAY_SOURCES src/file/mount.c)
    endif()
endif()

#
# Common compile settings
#

function(bluray_apply_compile_settings target)
    target_include_directories(${target}
        PRIVATE
            ${BLURAY_INCLUDE_DIRS})

    target_compile_definitions(${target} PRIVATE HAVE_CONFIG_H=1)

    if(WIN32)
        target_compile_definitions(${target} PRIVATE
            _CRT_SECURE_NO_WARNINGS
            _CRT_NONSTDC_NO_WARNINGS)
    elseif(APPLE)
        target_compile_definitions(${target} PRIVATE _DARWIN_C_SOURCE)
    else()
        target_compile_definitions(${target} PRIVATE _POSIX_C_SOURCE=200809L)
        if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
            target_compile_definitions(${target} PRIVATE _DEFAULT_SOURCE)
        endif()
    endif()

    target_compile_options(${target} PRIVATE
        $<$<COMPILE_LANGUAGE:C>:${BLURAY_C_STD_FLAG}>)

    if(MSVC)
        target_compile_options(${target} PRIVATE /W3 /utf-8 /wd4267)
    else()
        target_compile_options(${target} PRIVATE
            -Wall -Wextra -Wdisabled-optimization -Wpointer-arith
            -Wredundant-decls -Wcast-qual -Wwrite-strings -Wundef
            -Wshadow -Wmissing-prototypes)
    endif()

    set_target_properties(${target} PROPERTIES
        C_VISIBILITY_PRESET hidden
        VISIBILITY_INLINES_HIDDEN ON
        POSITION_INDEPENDENT_CODE ON)
endfunction()

function(bluray_link_dependencies target)
    if(HAVE_FT2)
        target_link_libraries(${target} PRIVATE Freetype::Freetype)
        if(WIN32)
            target_link_libraries(${target} PRIVATE gdi32)
        endif()
    endif()
    if(HAVE_FONTCONFIG)
        target_link_libraries(${target} PRIVATE Fontconfig::Fontconfig)
    endif()
    if(HAVE_LIBXML2)
        target_link_libraries(${target} PRIVATE LibXml2::LibXml2)
    endif()
    if(NOT WIN32)
        target_link_libraries(${target} PRIVATE Threads::Threads ${CMAKE_DL_LIBS})
    endif()
endfunction()

function(bluray_add_library target type export_api)
    add_library(${target} ${type} ${LIBBLURAY_SOURCES})
    bluray_apply_compile_settings(${target})
    bluray_link_dependencies(${target})

    target_include_directories(${target}
        PUBLIC
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/libbluray>
            $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

    if(export_api)
        target_compile_definitions(${target} PRIVATE BLURAY_API_EXPORT)
        if(MSVC)
            target_sources(${target} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/libbluray.def)
        endif()
    endif()

    set_target_properties(${target} PROPERTIES
        OUTPUT_NAME bluray
        PREFIX lib
        VERSION ${PROJECT_VERSION}
        SOVERSION ${LIBBLURAY_SOVERSION})
endfunction()

if(BUILD_SHARED_LIBS)
    bluray_add_library(bluray SHARED TRUE)
    set(BLURAY_MAIN_TARGET bluray)
    add_library(bluray::bluray ALIAS bluray)
endif()

if(BLURAY_BUILD_STATIC OR NOT BUILD_SHARED_LIBS)
    if(BUILD_SHARED_LIBS)
        bluray_add_library(bluray_static STATIC FALSE)
        set_target_properties(bluray_static PROPERTIES OUTPUT_NAME bluray_static)
        add_library(bluray::bluray_static ALIAS bluray_static)
        if(NOT BLURAY_MAIN_TARGET)
            set(BLURAY_MAIN_TARGET bluray_static)
        endif()
    else()
        bluray_add_library(bluray STATIC FALSE)
        set(BLURAY_MAIN_TARGET bluray)
        add_library(bluray::bluray ALIAS bluray)
    endif()
endif()

if(NOT BLURAY_MAIN_TARGET)
    message(FATAL_ERROR "Enable BUILD_SHARED_LIBS and/or BLURAY_BUILD_STATIC")
endif()

if(CMAKE_CXX_COMPILER)
    add_library(bluray_headers_cxx OBJECT cmake/bluray_headers.cpp)
    target_include_directories(bluray_headers_cxx PRIVATE ${BLURAY_INCLUDE_DIRS})
    target_compile_options(bluray_headers_cxx PRIVATE ${BLURAY_CXX_STD_FLAG})
    if(MSVC)
        target_compile_options(bluray_headers_cxx PRIVATE /W3 /utf-8)
    endif()
    add_dependencies(${BLURAY_MAIN_TARGET} bluray_headers_cxx)
endif()

#
# Tools, examples, and development tools
#

set(BLURAY_GETOPT_SOURCES)
if(WIN32)
    list(APPEND BLURAY_GETOPT_SOURCES src/compat/getopt.c)
else()
    check_function_exists(getopt BLURAY_HAVE_GETOPT)
    if(NOT BLURAY_HAVE_GETOPT)
        list(APPEND BLURAY_GETOPT_SOURCES src/compat/getopt.c)
    endif()
endif()

function(bluray_add_program name)
    add_executable(${name} ${ARGN} ${BLURAY_GETOPT_SOURCES})
    bluray_apply_compile_settings(${name})
    target_link_libraries(${name} PRIVATE ${BLURAY_MAIN_TARGET})
endfunction()

if(BLURAY_BUILD_TOOLS)
    bluray_add_program(bd_info src/tools/bd_info.c)
    bluray_add_program(bd_list_titles src/tools/bd_list_titles.c)
    bluray_add_program(bd_splice src/tools/bd_splice.c)
endif()

if(BLURAY_BUILD_EXAMPLES)
    bluray_add_program(index_dump src/examples/index_dump.c)
    bluray_add_program(libbluray_test src/examples/libbluray_test.c)
    bluray_add_program(sound_dump src/examples/sound_dump.c)
endif()

if(BLURAY_BUILD_DEVTOOLS)
    bluray_add_program(bdjo_dump src/devtools/bdjo_dump.c)
    bluray_add_program(bdj_test src/devtools/bdj_test.c)
    bluray_add_program(clpi_dump src/devtools/clpi_dump.c src/devtools/util.c)
    bluray_add_program(hdmv_test src/devtools/hdmv_test.c)
    bluray_add_program(mobj_dump src/devtools/mobj_dump.c src/libbluray/hdmv/mobj_print.c)
    if(HAVE_DIRENT_H)
        bluray_add_program(mpls_dump src/devtools/mpls_dump.c src/devtools/util.c)
    endif()
endif()

#
# Install
#

install(TARGETS ${BLURAY_MAIN_TARGET}
    EXPORT libblurayTargets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})

if(TARGET bluray_static)
    install(TARGETS bluray_static
        EXPORT libblurayTargets
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})
endif()

if(BLURAY_BUILD_TOOLS)
    install(TARGETS bd_info bd_list_titles bd_splice
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
endif()

install(FILES
    src/file/filesystem.h
    src/util/log_control.h
    src/libbluray/bluray.h
    src/libbluray/bluray-version.h
    src/libbluray/keys.h
    src/libbluray/player_settings.h
    src/libbluray/bdnav/clpi_data.h
    src/libbluray/bdnav/meta_data.h
    src/libbluray/decoders/overlay.h
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/libbluray)

install(EXPORT libblurayTargets
    FILE libblurayTargets.cmake
    NAMESPACE bluray::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libbluray)

message(STATUS "Font support (FreeType): ${HAVE_FT2}")
message(STATUS "Metadata support (libxml2): ${HAVE_LIBXML2}")
message(STATUS "Embedded libudfread: ON")
