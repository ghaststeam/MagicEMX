cmake_minimum_required(VERSION 3.20)

project(
    MagicEMX
    VERSION 0.1.0
    DESCRIPTION "MagicEMX Emulator"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_CXX_EXTENSIONS OFF)

if(MSVC)
    add_compile_options(/W4 /permissive-)
else()
    add_compile_options(
        -Wall
        -Wextra
        -Wpedantic
    )
endif()

include_directories(
    .
    AMDx86-64CORE
    GPU
    GUI
    Input
    MediaCon
)

file(GLOB_RECURSE SOURCES
    "*.cpp"
)

add_executable(MagicEMX ${SOURCES})

if(WIN32)

    target_link_libraries(MagicEMX
        user32
        gdi32
        shell32
        comdlg32
        ole32
        oleaut32
        advapi32
    )

endif()
