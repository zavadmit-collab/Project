cmake_minimum_required(VERSION 3.20)

project(main)

set(MAIN_SOURCES main.cpp)
set(LIB_SOURCES lib.cpp)
add_library(my_lib STATIC ${LIB_SOURCES})

add_executable(main ${MAIN_SOURCES})
target_link_libraries(main my_lib)