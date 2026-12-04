#  D.S. Leonard 2026 MIT
cmake_minimum_required(VERSION 3.15)

project("DLG4CoreSim")  # Use cononical project name/slot since all variants serve same purpose

file(GLOB GLOB_SRCS CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cc"
)

add_library(${PROJECT_NAME} INTERFACE)

target_include_directories(${PROJECT_NAME} INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

target_sources(${PROJECT_NAME} INTERFACE ${GLOB_SRCS})
