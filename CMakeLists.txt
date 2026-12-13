cmake_minimum_required(VERSION 3.20)
project(LearningSDL3 LANGUAGES CXX)

# Use modern C++20 and refuse to fall back to older standards
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Export compile_commands.json so editors (VS Code, clangd) get accurate autocomplete
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Find the installed SDL3 libraries on this system
find_package(SDL3 REQUIRED)
find_package(SDL3_image REQUIRED)
find_package(SDL3_ttf REQUIRED)

# Define the executable and its source files
add_executable(app
    src/main.cpp
)

# Tell the compiler where our own header files live
target_include_directories(app PRIVATE include)

# Enable helpful compiler warnings so bugs are caught early
target_compile_options(app PRIVATE -Wall -Wextra -Wpedantic)

# Link SDL3 libraries to our executable
target_link_libraries(app PRIVATE
    SDL3::SDL3
    SDL3_image::SDL3_image
    SDL3_ttf::SDL3_ttf
)
