cmake_minimum_required(VERSION 4.0)
project(JSON_Interpreter)

set(CMAKE_CXX_STANDARD 17)

add_executable(JSON_Interpreter main.cpp
        doctest.h)
