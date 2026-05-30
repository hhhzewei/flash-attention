CMAKE_MINIMUM_REQUIRED(VERSION 4.0)

project(flash_attention CXX CUDA)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CUDA_STANDARD 17)

include_directories(flash_attn/src)

list(APPEND CMAKE_PREFIX_PATH "D:/CppDevelop/Lib/libtorch") # 追加，避免覆盖build脚本里-D选项
find_package(Torch CONFIG REQUIRED)
find_package(NvidiaCutlass CONFIG REQUIRED) # vcpkg安装完成提示


add_executable(test main.cu flash_attn/flash_api.cu)
target_link_libraries(test PRIVATE torch
        PRIVATE nvidia::cutlass::cutlass nvidia::cutlass::tools::util)
