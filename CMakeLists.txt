#STEP 1
#run 'cmake -S . -B build' in project root
#STEP 2
#run 'cmake --build build'
cmake_minimum_required(VERSION 4.3.1)
project(MyCProject VERSION 1.0 LANGUAGES C)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include_directories(include)
file(GLOB_RECURSE SOURCES "src/*.c")
add_executable(${PROJECT_NAME} ${SOURCES})
