cmake_minimum_required(VERSION 3.6)

project(libnxml VERSION 0.18.5)

include(CPack)
include(GNUInstallDirs)

option(LIBNXML_BUILD_TESTING "Enable libnxml Examples as tests" ON)

find_package(CURL REQUIRED)
find_package(ZLIB)


set(PACKAGE ${PROJECT_NAME})
set(PACKAGE_VERSION ${libnxml_VERSION})

set(PACKAGE_NAME ${PROJECT_NAME})
set(PACKAGE_STRING "${PROJECT_NAME}-${libnxml_VERSION}")

set(VERSION ${libnxml_VERSION})

# Generate config.h from config.h.in
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/config.h.cmakein
    ${CMAKE_CURRENT_BINARY_DIR}/config.h  @ONLY
)

include_directories(${CMAKE_CURRENT_BINARY_DIR})

add_subdirectory(src)
if(LIBNXML_BUILD_TESTING)
# add_subdirectory(test)
endif()