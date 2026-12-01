cmake_minimum_required(VERSION 3.28)
project(rm_ballistic_solver CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_library(common_lib STATIC
    modules/common/src/types.cpp
    modules/common/src/math_utils.cpp
)
target_include_directories(common_lib PUBLIC
    modules/common/include
)

add_library(io_lib STATIC
    modules/io/src/data_loader.cpp
    modules/io/src/logger.cpp
)
target_include_directories(io_lib PUBLIC
    modules/io/include
)
target_link_libraries(io_lib PRIVATE common_lib)

add_library(solver_lib STATIC
    modules/solver/src/ballistic.cpp
    modules/solver/src/predictor.cpp
)
target_include_directories(solver_lib PUBLIC
    modules/solver/include
)
target_link_libraries(solver_lib PRIVATE common_lib)

add_executable(aim_runner
    apps/aim_runner/main.cpp
)
target_link_libraries(aim_runner PRIVATE
    common_lib
    io_lib
    solver_lib
)

add_executable(calib_check
    apps/calib_check/main.cpp
)
target_link_libraries(calib_check PRIVATE
    common_lib
    io_lib
)
