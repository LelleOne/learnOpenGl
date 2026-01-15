cmake_minimum_required(VERSION 3.17)

project(openGlTest)

find_package(glfw3 REQUIRED)
find_package(OpenGL REQUIRED)

add_executable(${PROJECT_NAME} src/glad.c src/main.cpp)

target_link_libraries(${PROJECT_NAME} GL dl glfw)
