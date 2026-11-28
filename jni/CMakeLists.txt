cmake_minimum_required(VERSION 3.22.1)
project(zygisk_fps_unlocker)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O2 -fvisibility=hidden -fno-rtti -fno-exceptions")

set(DOBBY_GENERATE_SHARED OFF CACHE BOOL "" FORCE)
set(DOBBY_BUILD_EXAMPLE OFF CACHE BOOL "" FORCE)
set(DOBBY_BUILD_TEST OFF CACHE BOOL "" FORCE)
add_subdirectory(dobby)

set(LSPLANT_BUILD_SHARED OFF CACHE BOOL "" FORCE)
add_subdirectory(lsplant/lsplant/src/main/jni)

find_library(log-lib log)

add_library(zygisk_fps_unlocker SHARED main.cpp)

target_include_directories(zygisk_fps_unlocker PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/lsplant/lsplant/src/main/jni/include
    ${CMAKE_CURRENT_SOURCE_DIR}/dobby/include
)

target_link_libraries(zygisk_fps_unlocker
    ${log-lib}
    lsplant
    dobby
)
