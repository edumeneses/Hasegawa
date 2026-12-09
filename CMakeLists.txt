cmake_minimum_required(VERSION 3.24 FATAL_ERROR)

project(Hasegawa CXX)

# VSTGUI on macOS compiles Objective-C++ sources.
if(APPLE)
  enable_language(OBJC)
  enable_language(OBJCXX)
endif()

# pffft is a static lib linked into the (shared) plugin module; on Linux that
# requires position-independent code or the link fails with "recompile with
# -fPIC".
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Max/MSP externals link the static CRT (/MT) on Windows, as the official
# max-sdk-base requires. Set it for the whole addon -- before Avendish and the
# object library are created -- so every target shares one runtime; mixing /MT
# and /MD trips MSVC with LNK2038. (CMP0091 is NEW via cmake_minimum_required.)
if(MSVC)
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

# The VSTGUI editor uses RTTI + exceptions (dynamic_cast, throw); avnd strips
# both by default, which makes VSTGUI's dynamic_cast crash. Keep them on. Must
# be set before Avendish is configured (its DisableExceptions target reads it).
set(AVND_USES_EXCEPTIONS ON CACHE BOOL "" FORCE)

# Use the Avendish the host already provides (e.g. ossia score); otherwise fetch it.
# The same CMakeLists builds this as an ossia/score add-on or as a standalone object.
find_package(Avendish QUIET)
if(NOT Avendish_FOUND)
  include(FetchContent)
  # TODO: revert to celtera/avendish once the VSTGUI editor
  # (celtera/avendish#139) and the VST3 list parameters (celtera/avendish#235)
  # are merged upstream.
  # Using the fork branch that combines both: the self-contained VSTGUI VST3
  # editor, with dropdowns for list parameters such as Source.
  FetchContent_Declare(
    Avendish
    GIT_REPOSITORY "https://github.com/edumeneses/avendish"
    GIT_TAG vst3-vstgui-editor-lists)
  FetchContent_Populate(Avendish)
  list(APPEND CMAKE_PREFIX_PATH "${avendish_SOURCE_DIR}")
  find_package(Avendish REQUIRED)
endif()

# PFFFT: the FFT behind the phase-vocoder harmonizer engine. Single precision
# only; skip its tests/benchmarks/examples/install.
include(FetchContent)
cmake_policy(SET CMP0135 NEW)
set(PFFFT_USE_TYPE_FLOAT   ON  CACHE BOOL "" FORCE)
set(PFFFT_USE_TYPE_DOUBLE  OFF CACHE BOOL "" FORCE)
set(PFFFT_USE_FFTPACK      OFF CACHE BOOL "" FORCE)
set(PFFFT_BUILD_TESTS      OFF CACHE BOOL "" FORCE)
set(PFFFT_BUILD_BENCHMARKS OFF CACHE BOOL "" FORCE)
set(PFFFT_BUILD_EXAMPLES   OFF CACHE BOOL "" FORCE)
set(INSTALL_PFFFT          OFF CACHE BOOL "" FORCE)
FetchContent_Declare(
  pffft
  GIT_REPOSITORY "https://github.com/marton78/pffft"
  GIT_TAG a4b03590cc2a4bea56f9721996e3057835799179)
FetchContent_MakeAvailable(pffft)

avnd_addon_init(NAME HasegawaAddon)

# CATEGORY audioplug: audio plug-in back-ends only (VST3 / CLAP / VST2). Keeps
# the godot/pd/max/python object back-ends -- and godot-cpp -- out of the build.
# Building the VST3 SDK from source carries funknown.cpp in its pluginterfaces
# lib, so the module's FUID symbols resolve; -Wl,--no-undefined below guards it.
avnd_addon_object(
  BASE HasegawaAddon
  C_NAME avnd_hasegawa
  CLASS Hasegawa
  CATEGORY audioplug
  MAIN_FILE "${CMAKE_CURRENT_SOURCE_DIR}/Hasegawa/Hasegawa.hpp"
  SOURCES
    Hasegawa/Hasegawa.cpp
    Hasegawa/Hasegawa.hpp
  DEPENDENCIES PFFFT::PFFFT)

avnd_addon_finalize(NAME HasegawaAddon
  UUID b4d2c8f1-6a3e-4b5d-9c7f-2e8a1d0b3f6c VERSION 1)

# On Linux the static link order leaves funknown.cpp's symbols
# (FUID::generate()/FUID()/FUnknownPrivate::atomicAdd, referenced by the SDK's
# base lib) unresolved, so the module fails to dlopen and hosts silently skip
# it. Compile funknown.cpp straight into the module target -- which already has
# the VST3 SDK include dirs -- and fail the link on any remaining undefined
# symbol. macOS/Windows resolve these on their own.
if(UNIX AND NOT APPLE AND VST3_SDK_ROOT AND TARGET avnd_hasegawa_vst3)
  target_sources(avnd_hasegawa_vst3
    PRIVATE "${VST3_SDK_ROOT}/pluginterfaces/base/funknown.cpp")
  target_link_options(avnd_hasegawa_vst3 PRIVATE "-Wl,--no-undefined")
endif()

# On Windows, the MSVC linker writes an import library (.lib) and an exports
# file (.exp) into the target's ARCHIVE_OUTPUT_DIRECTORY, which Avendish sets
# to the bundle's Contents/x86_64-win folder. Hosts do not use them, so write
# them to the build folder and leave the plug-in binary alone in the bundle.
if(WIN32 AND TARGET avnd_hasegawa_vst3)
  set_target_properties(avnd_hasegawa_vst3 PROPERTIES
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/vst3_implib")
endif()

# On macOS, Avendish links the VST3 binary as a plain module into
# vst3/<name>.vst3/Contents/MacOS and writes nothing else. The bundle then
# lacks Info.plist, PkgInfo and a bundle signature, so hosts and Gatekeeper
# reject it. Make the module a CMake CFBundle (CMake then writes
# Contents/Info.plist from our template), add PkgInfo, and sign the whole
# bundle after each link. The default identity "-" is an ad-hoc signature.
# Pass -DHASEGAWA_CODESIGN_IDENTITY="Developer ID Application: ..." to sign
# with a certificate (needed for notarization).
if(APPLE AND TARGET avnd_hasegawa_vst3)
  set(HASEGAWA_CODESIGN_IDENTITY "-" CACHE STRING
    "codesign identity for the macOS VST3 bundle (- for ad-hoc)")
  set(HASEGAWA_BUNDLE_VERSION "1.0")
  set_target_properties(avnd_hasegawa_vst3 PROPERTIES
    BUNDLE TRUE
    BUNDLE_EXTENSION vst3
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/vst3"
    MACOSX_BUNDLE_INFO_PLIST "${CMAKE_CURRENT_SOURCE_DIR}/cmake/VST3Info.plist.in"
    MACOSX_BUNDLE_BUNDLE_NAME "Hasegawa"
    MACOSX_BUNDLE_GUI_IDENTIFIER "io.github.edumeneses.hasegawa.vst3"
    MACOSX_BUNDLE_BUNDLE_VERSION "${HASEGAWA_BUNDLE_VERSION}"
    MACOSX_BUNDLE_SHORT_VERSION_STRING "${HASEGAWA_BUNDLE_VERSION}")
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/vst3_PkgInfo" "BNDL????")
  set(_hasegawa_codesign_flags --force --sign "${HASEGAWA_CODESIGN_IDENTITY}")
  if(NOT HASEGAWA_CODESIGN_IDENTITY STREQUAL "-")
    list(APPEND _hasegawa_codesign_flags --options runtime --timestamp)
  endif()
  add_custom_command(TARGET avnd_hasegawa_vst3 POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy
            "${CMAKE_CURRENT_BINARY_DIR}/vst3_PkgInfo"
            "$<TARGET_BUNDLE_CONTENT_DIR:avnd_hasegawa_vst3>/PkgInfo"
    COMMAND codesign ${_hasegawa_codesign_flags}
            "$<TARGET_BUNDLE_DIR:avnd_hasegawa_vst3>"
    VERBATIM)
endif()
