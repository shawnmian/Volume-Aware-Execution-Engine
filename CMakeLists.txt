cmake_minimum_required(VERSION 3.25)
project(VolumeAwareExecutionEngine VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(execution_engine src/main.cpp)

target_include_directories(execution_engine PRIVATE include)

target_compile_options(execution_engine PRIVATE -Wall -Wextra -Wpedantic)
