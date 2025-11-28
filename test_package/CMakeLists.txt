cmake_minimum_required(VERSION 3.15)
project(PackageTest CXX)

message(STATUS "CMAKE_PREFIX_PATH: ${CMAKE_PREFIX_PATH}")
#find_package(hello CONFIG REQUIRED)

add_executable(example src/example.cpp)
target_include_directories(example PRIVATE ../include/)
target_link_libraries(example PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/libhello.a)
