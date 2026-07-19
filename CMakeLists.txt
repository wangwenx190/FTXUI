cmake_minimum_required(VERSION 4.0)

project(ftxui
    VERSION 7.0.1
    DESCRIPTION "C++ Functional Terminal User Interface."
    LANGUAGES CXX
)

if(WIN32)
    enable_language(RC)
endif()
if(NOT DEFINED CMAKE_BUILD_TYPE AND NOT DEFINED CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE "Release")
endif()
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)
set(CMAKE_CXX_VISIBILITY_PRESET "hidden")
if(NOT "x${CMAKE_CXX_FLAGS}" STREQUAL "x")
    if(MSVC)
        string(REGEX REPLACE " [/-]W[01234] " " " CMAKE_CXX_FLAGS ${CMAKE_CXX_FLAGS})
    else()
        string(REGEX REPLACE " -W(all)?(extra)? " " " CMAKE_CXX_FLAGS ${CMAKE_CXX_FLAGS})
        string(REGEX REPLACE " -[W]?pedantic " " " CMAKE_CXX_FLAGS ${CMAKE_CXX_FLAGS})
    endif()
endif()
string(APPEND CMAKE_CXX_FLAGS " -w ")

set(__top_level ON)
if("x${CMAKE_SOURCE_DIR}" STREQUAL "x${PROJECT_SOURCE_DIR}")
    message("FTXUI: Building as a top-level project.")
else()
    set(__top_level OFF)
    message("FTXUI: Building as a subproject.")
endif()

option(FTXUI_BUILD_SHARED "Build shared library edition of FTXUI." ON)
option(FTXUI_BUILD_STATIC "Build static library edition of FTXUI." ON)
option(FTXUI_BUILD_MODULES "Build the C++20 modules edition of FTXUI." OFF)
option(FTXUI_INSTALL "Enable installation for FTXUI." OFF)
if(NOT FTXUI_BUILD_SHARED AND NOT FTXUI_BUILD_STATIC)
    message(SEND_ERROR "You MUST build either the shared library or the static library or both of them!")
endif()

set(__targets)
if(FTXUI_BUILD_SHARED)
    add_library(${PROJECT_NAME}_shared SHARED)
    add_library(${PROJECT_NAME}::${PROJECT_NAME}_shared ALIAS ${PROJECT_NAME}_shared)
    set_target_properties(${PROJECT_NAME}_shared PROPERTIES OUTPUT_NAME ${PROJECT_NAME})
    if(WIN32)
        target_sources(${PROJECT_NAME}_shared PRIVATE ${PROJECT_NAME}.rc)
    endif()
    list(APPEND __targets ${PROJECT_NAME}_shared)
endif()
if(FTXUI_BUILD_STATIC)
    add_library(${PROJECT_NAME}_static STATIC)
    add_library(${PROJECT_NAME}::${PROJECT_NAME}_static ALIAS ${PROJECT_NAME}_static)
    list(APPEND __targets ${PROJECT_NAME}_static)
endif()
if(FTXUI_BUILD_SHARED AND NOT FTXUI_BUILD_STATIC)
    add_library(${PROJECT_NAME}::${PROJECT_NAME} ALIAS ${PROJECT_NAME}_shared)
endif()
if(FTXUI_BUILD_STATIC AND NOT FTXUI_BUILD_SHARED)
    add_library(${PROJECT_NAME}::${PROJECT_NAME} ALIAS ${PROJECT_NAME}_static)
endif()

include(GNUInstallDirs)
file(GLOB_RECURSE __sources LIST_DIRECTORIES false CONFIGURE_DEPENDS
    "include/ftxui/*.hpp"
    "src/ftxui/*.hpp"
    "src/ftxui/*.cpp"
)
foreach(__target IN LISTS __targets)
    target_sources(${__target} PRIVATE ${__sources})
    target_include_directories(${__target}
        PUBLIC
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
            $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
        PRIVATE
            ${CMAKE_CURRENT_SOURCE_DIR}/src
    )
    # The original FTXUI ships three separate libraries (screen/dom/component)
    # and marks each library's exported symbols with FTXUI_EXPORT(<component>),
    # resolved via IS_FTXUI_<component>_IMPL. Merging them into a single target
    # only requires defining all three implementation macros at once, so every
    # FTXUI_EXPORT(...) annotation expands to the export annotation unchanged;
    # this part needs no header edits.
    target_compile_definitions(${__target} PRIVATE
        IS_FTXUI_SCREEN_IMPL=1
        IS_FTXUI_DOM_IMPL=1
        IS_FTXUI_COMPONENT_IMPL=1
    )
    # The shared library exports its public symbols through the existing
    # FTXUI_EXPORT(...) machinery: COMPONENT_BUILD (PUBLIC, so consumers see the
    # matching dllimport/visibility annotation) under hidden default visibility.
    # Only the static library leaves COMPONENT_BUILD undefined so its annotations
    # are empty.
    #
    # Two headers had to be massaged so this also compiles on MSVC, whose
    # __declspec(dllexport) is stricter than GCC/Clang visibility attributes:
    #   * include/ftxui/component/event.hpp - MSVC C2487 fires on every
    #     declarator after the first in a multi-declarator static-member
    #     statement of a dllexport class (e.g. `static const Event F1, F2, ...;`).
    #     Each such statement is written one declarator per statement instead.
    #   * include/ftxui/dom/node.hpp - the `friend Render(...)` declaration is
    #     annotated with FTXUI_EXPORT(DOM) to match the exported namespace-scope
    #     declaration below it (MSVC C2375 otherwise).
    get_target_property(__type ${__target} TYPE)
    if(NOT "x${__type}" STREQUAL "xSTATIC_LIBRARY")
        target_compile_definitions(${__target} PUBLIC COMPONENT_BUILD)
    endif()
    # FTXUI sources contain UTF-8 literals; MSVC must be told to decode them as
    # UTF-8 regardless of whether this is a top-level or subproject build.
    if(MSVC)
        target_compile_options(${__target} PRIVATE "/utf-8")
    endif()
    if(__top_level)
        if(WIN32)
            target_compile_definitions(${__target} PRIVATE
                UNICODE _UNICODE
                NOMINMAX
                WIN32_LEAN_AND_MEAN
            )
        endif()
        if(MSVC)
            target_compile_options(${__target} PRIVATE
                /Zc:__cplusplus
                $<$<NOT:$<CONFIG:Debug>>:/Gw /Gy /Zc:inline>
            )
            target_link_options(${__target} PRIVATE
                $<$<NOT:$<CONFIG:Debug>>:/OPT:REF /OPT:ICF>
            )
        else()
            target_compile_options(${__target} PRIVATE
                $<$<NOT:$<CONFIG:Debug>>:-ffunction-sections -fdata-sections>
            )
            if(APPLE)
                target_link_options(${__target} PRIVATE
                    $<$<NOT:$<CONFIG:Debug>>:-Wl,-dead_strip>
                )
            else()
                target_link_options(${__target} PRIVATE
                    $<$<NOT:$<CONFIG:Debug>>:-Wl,--gc-sections>
                )
            endif()
        endif()
    endif()
    set_target_properties(${__target} PROPERTIES VERSION ${PROJECT_VERSION})
    if(NOT "x${__type}" STREQUAL "xSTATIC_LIBRARY")
        set_target_properties(${__target} PROPERTIES SOVERSION ${PROJECT_VERSION_MAJOR})
    endif()
    if(FTXUI_INSTALL)
        install(TARGETS ${__target}
            RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
            LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
            ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        )
    endif()
endforeach()

# C++20 modules. The module interface units only forward the public headers
# via #include <ftxui/...>, so they link to the base library for symbols and
# inherit its public include directory.
if(FTXUI_BUILD_MODULES)
    set(__module_base)
    if(TARGET ${PROJECT_NAME}::${PROJECT_NAME}_shared)
        set(__module_base ${PROJECT_NAME}::${PROJECT_NAME}_shared)
    elseif(TARGET ${PROJECT_NAME}::${PROJECT_NAME}_static)
        set(__module_base ${PROJECT_NAME}::${PROJECT_NAME}_static)
    else()
        message(SEND_ERROR
            "FTXUI_BUILD_MODULES requires a base library; "
            "enable FTXUI_BUILD_SHARED or FTXUI_BUILD_STATIC.")
    endif()

    add_library(${PROJECT_NAME}-modules)
    add_library(${PROJECT_NAME}::modules ALIAS ${PROJECT_NAME}-modules)
    target_sources(${PROJECT_NAME}-modules
        PUBLIC FILE_SET CXX_MODULES FILES
            src/ftxui/ftxui.cppm
            src/ftxui/component.cppm
            src/ftxui/dom.cppm
            src/ftxui/screen.cppm
            src/ftxui/util.cppm
    )
    target_link_libraries(${PROJECT_NAME}-modules PUBLIC ${__module_base})
    target_compile_features(${PROJECT_NAME}-modules PUBLIC cxx_std_20)
    # TODO: Explain why this is needed (kept from upstream).
    if(CMAKE_COMPILER_IS_GNUCXX)
        target_compile_options(${PROJECT_NAME}-modules PUBLIC -fmodules-ts)
    endif()

    if(FTXUI_INSTALL)
        install(TARGETS ${PROJECT_NAME}-modules
            FILE_SET CXX_MODULES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/ftxui
        )
    endif()
endif()

if(FTXUI_INSTALL)
    install(DIRECTORY include/ftxui
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
        FILES_MATCHING PATTERN "*.hpp"
    )
endif()
