# =============================================================
# Copyright (c) 2026-2027 PhiARC Inc
# SPDX-License-Identifier: Apache-2.0
# https://gitlab.com/phiarc/images-manager
# =============================================================
# Path /src/CMakeLists.txt
# CMakeLists of source directory.


add_executable(ImagesManager Main.cpp)
target_compile_features(ImagesManager PRIVATE cxx_std_23)

target_include_directories(ImagesManager
    PUBLIC
        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${PROJECT_BINARY_DIR}/generated>
)

target_link_libraries(ImagesManager
    PRIVATE
        tomlplusplus::tomlplusplus
)
