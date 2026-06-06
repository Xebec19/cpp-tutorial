cmake_minimum_required(VERSION 3.5)

project(cpp-tutorial LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(cpp-tutorial main.cpp
    src/include/dog.h
    src/dog.cpp)
target_include_directories(cpp-tutorial PRIVATE ${CMAKE_SOURCE_DIR}/src/include)

include(GNUInstallDirs)
install(TARGETS cpp-tutorial
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
