cmake_minimum_required(VERSION 3.15)
project(hello CXX)




add_library(hello src/hello.cpp)
target_include_directories(hello PUBLIC include)

set_target_properties(hello PROPERTIES PUBLIC_HEADER "include/hello.h")
#file(COPY ${CMAKE_SOURCE_DIR}/build/libhello.a DESTINATION ${CMAKE_SOURCE_DIR}/test_package)

install(TARGETS hello DESTINATION ${CMAKE_SOURCE_DIR}/test_package)
