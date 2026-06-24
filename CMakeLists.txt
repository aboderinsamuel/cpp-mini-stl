cmake_minimum_required(VERSION 3.20)

project(cpp_mini_stl LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(mini_stl INTERFACE)

target_include_directories(mini_stl INTERFACE
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

add_executable(demo src/main.cpp
        tests/test_cases.cpp
        benchmarks/benchmark.cpp)

target_link_libraries(demo PRIVATE mini_stl)