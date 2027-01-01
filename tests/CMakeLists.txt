# =============================================================
# Copyright (c) 2026-2027 PhiARC Inc
# SPDX-License-Identifier: Apache-2.0
# https://gitlab.com/phiarc/images-manager
# =============================================================
# Path /tests/CMakeLists.txt
# CMakeLists of Tests.


enable_testing()

FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG v1.18.0
        GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(googletest)


add_executable(ImagesManager_Test
        EmptyTest.cpp
)

target_link_libraries(ImagesManager_Test
        PRIVATE
        GTest::gtest_main
)

include(GoogleTest)

gtest_discover_tests(ImagesManager_Test)
