cmake_minimum_required(VERSION 3.14)
project(queenPin)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(FetchContent)
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
)
FetchContent_MakeAvailable(googletest)

enable_testing()

add_library(queenPin src/board.cpp)
target_include_directories(queenPin PUBLIC include)

add_executable(main src/main.cpp)
target_link_libraries(main PRIVATE queenPin)

add_executable(queenPin_tests tests/test_board.cpp)
target_link_libraries(queenPin_tests PRIVATE queenPin GTest::gtest_main)

include(GoogleTest)
gtest_discover_tests(queenPin_tests)
