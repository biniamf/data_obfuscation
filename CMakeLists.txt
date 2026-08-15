cmake_minimum_required(VERSION 3.13)

project(VariableEncodingTool LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Building a standalone Clang-based tool requires the LLVM and Clang CMake
# packages, which provide the include paths, compiler definitions and the
# prebuilt libraries (clang*, LLVM) that the tool links against. Loading them
# makes the Clang CMake helpers available instead of failing with
# "Unknown CMake command add_clang_executable".
find_package(LLVM REQUIRED CONFIG)
find_package(Clang REQUIRED CONFIG)

message(STATUS "Using LLVMConfig.cmake in: ${LLVM_DIR}")
message(STATUS "Using ClangConfig.cmake in: ${CLANG_DIR}")

include_directories(SYSTEM ${LLVM_INCLUDE_DIRS})
include_directories(SYSTEM ${CLANG_INCLUDE_DIRS})

separate_arguments(LLVM_DEFINITIONS_LIST NATIVE_COMMAND "${LLVM_DEFINITIONS}")
add_definitions(${LLVM_DEFINITIONS_LIST})

# The Clang based data obfuscation tool (AST transformer + rewriter).
file(GLOB TRANSFORMER_SOURCES "Transformer/*.cpp")
add_executable(Transformer ${TRANSFORMER_SOURCES})

target_link_libraries(Transformer
  PRIVATE
    clangAST
    clangBasic
    clangDriver
    clangFrontend
    clangFrontendTool
    clangLex
    clangParse
    clangRewrite
    clangSema
    ${LLVM_LINK_LIBS}
)
