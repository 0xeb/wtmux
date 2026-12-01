cmake_minimum_required(VERSION 3.20)
project(tmux_native_port VERSION 0.0.2 LANGUAGES C)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}")
add_subdirectory(src)
