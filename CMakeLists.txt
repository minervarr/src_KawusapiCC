cmake_minimum_required(VERSION 3.22.1)
project(kobuzapi_core LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Reusable native engine (HTTP, tagging, utils) from the src_ArchiveEngine
# submodule (folder named like its repository). On desktop the consumer may
# already have CURL::libcurl and a `tag` (TagLib) target in scope (see
# third_party/src_ArchiveEngine/net and tag CMakeLists.txt); when it does not,
# this file falls back to the system TagLib (libcurl is found by the engine
# itself) so the repository configures standalone. On Android both are
# cross-compiled automatically.
if(NOT ANDROID AND NOT TARGET tag)
    find_package(taglib CONFIG REQUIRED)
    add_library(tag INTERFACE)
    target_link_libraries(tag INTERFACE TagLib::tag)
endif()
set(ARC_BUILD_ARCHIVE OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_NET ON CACHE BOOL "" FORCE)
set(ARC_BUILD_TAG ON CACHE BOOL "" FORCE)
add_subdirectory(
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party/src_ArchiveEngine
    ${CMAKE_CURRENT_BINARY_DIR}/archive_engine
)

# Platform-agnostic API library — no JNI here (the Android glue is a recipe in doc_KobuzapiLib).
add_library(kobuzapi_core STATIC
    core/errors.cc
    core/json.cc
    core/credentials.cc
    api/requests.cc
    api/service.cc
    metadata/extractor.cc
    metadata/performers.cc
    metadata/embedder.cc
    download/download.cc
)

target_include_directories(kobuzapi_core PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
)
target_compile_features(kobuzapi_core PUBLIC cxx_std_17)

target_link_libraries(kobuzapi_core PUBLIC arc_util arc_net arc_tag)
