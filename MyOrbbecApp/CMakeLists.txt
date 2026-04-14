# 指定CMake版本
cmake_minimum_required(VERSION 3.10) 
# 指定目标系统
set(CMAKE_SYSTEM_NAME Linux)
# 指定目标平台
set(CMAKE_SYSTEM_PROCESSOR arm)
# 指定项目名称 
project(MyOrbbecApp)  

# 1. 查找 OpenCV（utils 中的 CVWindow 依赖它）
find_package(OpenCV REQUIRED)

# 2. 查找 Orbbec SDK（使用官方 config 文件）
set(OrbbecSDK_DIR "${CMAKE_SOURCE_DIR}/lib/orbbecsdk/lib")
find_package(OrbbecSDK REQUIRED)

# 3. 查找并设置线程库
find_package(Threads REQUIRED)

# 添加源代码文件
add_executable(${PROJECT_NAME}
    src/main.cpp
    lib/orbbecsdk/utils/utils.cpp
    lib/orbbecsdk/utils/utils_opencv.cpp
    lib/orbbecsdk/utils/utils_c.c  
)

# 添加头文件搜索路径
target_link_libraries(${PROJECT_NAME} ob::OrbbecSDK ${OpenCV_LIBS}  Threads::Threads)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${CMAKE_SOURCE_DIR}/lib/orbbecsdk/include          # 用于 <libobsensor/ObSensor.hpp>
    ${CMAKE_SOURCE_DIR}/lib/orbbecsdk/utils            # 用于 utils.hpp, utils_opencv.hpp 等
)

include_directories(lib/orbbecsdk/include)
add_subdirectory(lib/orbbecsdk/utils)


set_target_properties(${PROJECT_NAME} PROPERTIES
    INSTALL_RPATH "${CMAKE_SOURCE_DIR}/lib/orbbecsdk/lib"
    BUILD_RPATH "${CMAKE_SOURCE_DIR}/lib/orbbecsdk/lib"
)
