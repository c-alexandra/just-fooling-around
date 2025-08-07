cmake_minimum_required(VERSION 4.0.3)
project(MyCMakeProject VERSION 0.1.0 LANGUAGES CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(CTest)
enable_testing()

# Define directory variables
set(LIB_DIR "inc")
set(SRC_DIR "src")

add_executable(MyCMakeProject 
    ${SRC_DIR}/main.cpp
)