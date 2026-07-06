cmake_minimum_required(VERSION 3.10)

project(sdl_tutorial LANGUAGES CXX)

add_executable(sdl_tutorial 
    sdl_tutorial.cpp
)

set_target_properties(sdl_tutorial PROPERTIES CXX_STANDARD 17)

include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3_image-3.4.4/include
    ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3-3.4.12/include
)

link_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3_image-3.4.4/lib/x64
    ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3-3.4.12/lib/x64
)

find_library(sdl_remote SDL3 HINTS ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3-3.4.12/lib/x64)
find_library(sdl_image_remote SDL3_image HINTS ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3_image-3.4.4/lib/x64)

target_link_libraries(sdl_tutorial PRIVATE ${sdl_remote} ${sdl_image_remote})

add_custom_command(TARGET sdl_tutorial POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3-3.4.12/lib/x64/SDL3.dll
        $<TARGET_FILE_DIR:sdl_tutorial>
)

add_custom_command(TARGET sdl_tutorial POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_CURRENT_SOURCE_DIR}/external/SDL3_image-3.4.4/lib/x64/SDL3_image.dll
        $<TARGET_FILE_DIR:sdl_tutorial>
)