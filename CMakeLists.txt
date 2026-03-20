cmake_minimum_required(VERSION 4.1)
project(synth)

set(CMAKE_CXX_STANDARD 20)

add_subdirectory("portaudio" EXCLUDE_FROM_ALL)
add_executable(synth main.cpp)
target_link_libraries(synth portaudio)

target_include_directories(synth PRIVATE "portaudio/include")
