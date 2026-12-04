cmake_minimum_required(VERSION 3.21)
project(ParticleSystem)

set(CMAKE_CXX_STANDARD 20)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")

include(CopyAssets)

include_directories(${PROJECT_SOURCE_DIR}/libs/imgui)

find_package(SDL2 CONFIG REQUIRED)
find_package(SDL2_image CONFIG REQUIRED)
#find_package(imgui CONFIG REQUIRED)
find_package(glm CONFIG QUIET)
if(NOT TARGET glm::glm)
    # Fall back to the copy vendored in libs/glm
    message(STATUS "glm package not found, using vendored libs/glm")
    add_library(glm::glm INTERFACE IMPORTED)
    target_include_directories(glm::glm INTERFACE ${PROJECT_SOURCE_DIR}/libs)
endif()

file(GLOB_RECURSE SRC "src/*.cpp" "libs/imgui/*.cpp")
message(STATUS "Add source files:")
foreach(SRC_FILE IN LISTS SRC)
    message(STATUS "${SRC_FILE}")
endforeach()
message(STATUS "")

add_executable(${PROJECT_NAME} ${SRC})
if(MINGW)
    target_link_options(${PROJECT_NAME} PRIVATE -mconsole)
endif()

# Link libraries
target_link_libraries(${PROJECT_NAME} PRIVATE
        SDL2::SDL2
        SDL2::SDL2main
        SDL2_image::SDL2_image
        glm::glm)

copy_assets_for(${PROJECT_NAME}
    ${CMAKE_SOURCE_DIR}/assets
)

#cmake_minimum_required(VERSION 3.21)
#
#project(imp)
#
## SETUP VARIABLES:
#
## list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/build/modules)
#set(CMAKE_CXX_STANDARD 20)
#
#set(CMAKE_INCLUDE_PATH ${PROJECT_SOURCE_DIR}/include)
#set(OUTPUT_DIR "${CMAKE_SOURCE_DIR}/bin/${CMAKE_BUILD_TYPE}")
#set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${OUTPUT_DIR}")
#set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${OUTPUT_DIR}")
#set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${OUTPUT_DIR}")
#
#
## SETUP SDL2
#
## find_package(SDL2 REQUIRED)   # <<< probably best practice.
#                                # But lets do it manually for now.
#                                #   The downside is that if the development environment
#                                #   differ from others (which they tend to do).
#                                #   Therefore each developer must change the SDL2 paths to their SDL2 folder.
#                                #   ...and libs is probably not compatible with all compilers.
#
## NOTE: Folders here contain both SDL2 and SDL2_image files.
##set(SDL2_LIB_DIR C:/lib/SDL/mingw/x86/lib)
##set(SDL2_INCLUDE_DIR C:/lib/SDL/mingw/x86/include)
##set(SDL2_LIBRARY C:/lib/SDL/mingw/x86/bin)
#
## SETUP INCLUDE AND LINK DIRS:
#
#
#include_directories(
#    ${SDL2_INCLUDE_DIR}
#    ${PROJECT_SOURCE_DIR}/libs
#)
#
#link_directories(
#    ${SDL2_LIB_DIR}
#)
#
#
## INCLUDE FILES THAT SHOULD BE COMPILED:
#
#file(GLOB_RECURSE SRC "src/*.cpp" "libs/imgui/*.cpp")
#
#message(STATUS "Add source files:")
#foreach(SRC_FILE IN LISTS SRC)
#    message(STATUS "${SRC_FILE}")
#endforeach()
#message(STATUS "")
#
#add_executable(${PROJECT_NAME} ${SRC})
#
#
## LINK PROGRAM
#
#target_link_libraries(
#    ${PROJECT_NAME}
#        mingw32
#        SDL2main
#        SDL2
#        SDL2_image
#)
#
#
## COPY OVER STATIC FILES
#
#message(STATUS "Copying all assets to destination folder...")
#file(
#    COPY assets
#    DESTINATION ${OUTPUT_DIR}
#)
#
#message(STATUS "Copying all dependencies to destination folder...")
#file(GLOB PROJECT_DEPENDENCIES ${SDL2_LIBRARY}/*.dll)
#
#foreach(Dependency IN LISTS PROJECT_DEPENDENCIES)
#    file(
#        COPY ${Dependency}
#        DESTINATION ${OUTPUT_DIR}
#    )
#endforeach()