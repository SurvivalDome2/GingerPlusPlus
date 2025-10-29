cmake_minimum_required(VERSION 4.1.0)

option(BUILD_ENGINE "Build the main engine" OFF)
option(BUILD_GAME "Build the game" OFF)

if (BUILD_ENGINE)
    project(ginger LANGUAGES CXX)

    set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin/engine)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)

    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
    set(CMAKE_CXX_EXTENSIONS OFF)

    find_package(Vulkan)

    set(ENGINE_SOURCES
        engine/src/core/logger.cpp
        engine/src/core/event_system.cpp
        engine/src/core/gr_utils.cpp
        engine/src/core/multi_thread.cpp
        engine/src/core/window.cpp
    )

    set(GRAPHICS_SOURCES
        engine/src/graphics/vulkan_renderer.cpp
        engine/src/graphics/vulkan_utils.cpp
        engine/src/graphics/shader.cpp
        engine/src/graphics/texture.cpp
    )

    add_library(ginger STATIC
        ${ENGINE_SOURCES}
        ${GRAPHICS_SOURCES}
    )

    target_include_directories(ginger PUBLIC engine/include)

    target_link_libraries(ginger
        PUBLIC Vulkan::Vulkan
        PRIVATE user32 gdi32
    )

    target_compile_options(ginger PRIVATE
      $<$<CXX_COMPILER_ID:MSVC>:/W4 /WX>
      $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wall -Wextra -Wpedantic -Werror
          -Wno-empty-translation-unit
          -Wno-newline-eof
          -Wno-deprecated-declarations
          -Wno-incompatible-pointer-types-discards-qualifiers>
    )
endif()

if (BUILD_GAME)
    project(game LANGUAGES CXX)

    set(GINGER_LIB_PATH "${CMAKE_SOURCE_DIR}/bin/engine/ginger.lib")

    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin/game)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)

    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
    set(CMAKE_CXX_EXTENSIONS OFF)

    set(CORE_SOURCES
        game/src/core/window_procs.cpp
    )

    add_executable(game WIN32
        game/src/core/main.cpp
        ${CORE_SOURCES}
    )

    target_include_directories(game PRIVATE
        game/include
        engine/include
    )

    target_link_libraries(game PRIVATE
        ${GINGER_LIB_PATH}
        Vulkan::Vulkan
    )
endif()