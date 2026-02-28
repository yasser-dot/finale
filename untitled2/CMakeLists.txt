cmake_minimum_required(VERSION 4.0)
project(untitled2)

set(CMAKE_CXX_STANDARD 20)

add_executable(untitled2 main.cpp
        headerfiles/student.h
        headerfiles/student.cpp
        headerfiles/course.h
headerfiles/course.cpp
        headerfiles/utils.h
headerfiles/utils.cpp
headerfiles/storage.h
headerfiles/storage.cpp)

