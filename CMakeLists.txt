cmake_minimum_required(VERSION 3.0.2)
project(ig_lio)

set(CMAKE_CXX_STANDARD 17)

set(CMAKE_BUILD_TYPE Release)
set(CMAKE_CXX_FLAGS_RELEASE "-O3 ${CMAKE_CXX_FLAGS} -Wall")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${OpenMP_CXX_FLAGS}")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${OpenMP_C_FLAGS}")

## Find catkin macros and libraries
## if COMPONENTS list like find_package(catkin REQUIRED COMPONENTS xyz)
## is used, also find other catkin packages
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  roslib
  pcl_ros
  tf
  # livox_ros_driver
)

## System dependencies are found with CMake's conventions
# find_package(Boost REQUIRED COMPONENTS system)
find_package(Eigen3 REQUIRED)
find_package(PCL 1.8 REQUIRED)
find_package(TBB REQUIRED)


option(USE_GLOG "option for use glog as logger" ON)
if (USE_GLOG)
  add_definitions(-DUSE_GLOG)
  message(STATUS "---------------------------")
  message(STATUS "--------- USE GLOG --------")
  message(STATUS "---------------------------")

  message("Current CPU archtecture: ${CMAKE_SYSTEM_PROCESSOR}")
  if(CMAKE_SYSTEM_PROCESSOR MATCHES "(x86)|(X86)|(amd64)|(AMD64)" )
    message("X86 architecture detected.")

    # 检查操作系统是否为 Linux
    if(UNIX AND NOT APPLE)
      message(STATUS "Detected Linux system")

      # 获取操作系统版本
      execute_process(
        # 执行 lsb_release -r 命令, 用于获取操作系统的版本号, 
        # 返回类似Release: 18.04 或 Release: 20.04
        COMMAND lsb_release -r  
        # 将命令的输出存储到变量 OS_VERSION 中
        OUTPUT_VARIABLE OS_VERSION  
        # 去除输出中的尾部空白字符(例如换行符或空格)
        OUTPUT_STRIP_TRAILING_WHITESPACE 
      )
      message(STATUS "Raw OS version: ${OS_VERSION}")

      # 提取版本号(例如 "18.04" 或 "20.04")
      string(REGEX MATCH "[0-9]+\\.[0-9]+" UBUNTU_VERSION ${OS_VERSION})
      message(STATUS "X86 Ubuntu version detected: ${UBUNTU_VERSION}")

      # 根据版本号链接不同的 glog 库
      if(${UBUNTU_VERSION} VERSION_EQUAL "18.04")
        message(STATUS "Configuring for X86 Ubuntu 18.04")
        # 在CMake中, 使用set(GLOG_LINK_LIB xxx)设置的变量默认是字符串类型. 
        # CMake的变量类型实际上是非常灵活的, 会根据上下文自动处理为合适的类型. 
        # 但如果没有特殊说明, 变量的默认类型是字符串. 
        set(GLOG_LINK_LIB glog)
          
      elseif(${UBUNTU_VERSION} VERSION_EQUAL "20.04")
        message(STATUS "Configuring for X86 Ubuntu 20.04")
        
        find_package(glog REQUIRED)
        set(GLOG_LINK_LIB glog::glog)
          
      else()
        message(WARNING "Unsupported X86 Ubuntu version: ${UBUNTU_VERSION}")
      endif()

      # 输出 GLOG 配置信息
      message(STATUS "GLOG_LINK_LIB: ${GLOG_LINK_LIB}")
    else()
      message(FATAL_ERROR "This script only supports Linux systems")
    endif()
  elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "(arm)|(aarch64)")
    # 针对 ARM 处理器的设置
    message("ARM architecture detected.")

    # 检查操作系统是否为 Linux
    if(UNIX AND NOT APPLE)
      message(STATUS "Detected Linux system")

      # 获取操作系统版本
      execute_process(
        # 执行 lsb_release -r 命令, 用于获取操作系统的版本号, 
        # 返回类似Release: 18.04 或 Release: 20.04
        COMMAND lsb_release -r  
        # 将命令的输出存储到变量 OS_VERSION 中
        OUTPUT_VARIABLE OS_VERSION  
        # 去除输出中的尾部空白字符(例如换行符或空格)
        OUTPUT_STRIP_TRAILING_WHITESPACE 
      )
      message(STATUS "Raw OS version: ${OS_VERSION}")

      # 提取版本号(例如 "18.04" 或 "20.04")
      string(REGEX MATCH "[0-9]+\\.[0-9]+" UBUNTU_VERSION ${OS_VERSION})
      message(STATUS "ARM Ubuntu version detected: ${UBUNTU_VERSION}")

      # 根据版本号链接不同的 glog 库
      if(${UBUNTU_VERSION} VERSION_EQUAL "18.04")
        message(STATUS "Configuring for ARM Ubuntu 18.04")
        # 在CMake中, 使用set(GLOG_LINK_LIB xxx)设置的变量默认是字符串类型. 
        # CMake的变量类型实际上是非常灵活的, 会根据上下文自动处理为合适的类型. 
        # 但如果没有特殊说明, 变量的默认类型是字符串. 
        set(GLOG_LINK_LIB glog)
          
      elseif(${UBUNTU_VERSION} VERSION_EQUAL "20.04")
        message(STATUS "Configuring for ARM Ubuntu 20.04")
        
        # find_package(glog REQUIRED)
        # set(GLOG_LINK_LIB glog::glog)
        set(GLOG_LINK_LIB glog)
          
      else()
        message(WARNING "Unsupported ARM Ubuntu version: ${UBUNTU_VERSION}")
      endif()

      # 输出 GLOG 配置信息
      message(STATUS "GLOG_LINK_LIB: ${GLOG_LINK_LIB}")
    else()
      message(FATAL_ERROR "This script only supports Linux systems")
    endif()
  else()
    message("Invalid CPU archtecture!")
  endif()

  message(STATUS "---------------------------")
  message(STATUS "--------- END GLOG --------")
  message(STATUS "---------------------------")
endif(USE_GLOG)


# sophus
include_directories(${PROJECT_SOURCE_DIR}/thirdparty/sophus)

catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES gicp_lio
#  CATKIN_DEPENDS roscpp rospy std_msgs
#  DEPENDS system_lib
)

include_directories(
  include 
)

include_directories(SYSTEM
  ${catkin_INCLUDE_DIRS}	
)

add_executable(${PROJECT_NAME}_node 
  src/ig_lio_node
  src/pointcloud_preprocess.cpp
  src/lio.cpp
  src/voxel_map.cpp
  src/SymmetricEigenSolver.cpp
  src/timer.cpp
  src/faster_voxel_grid.cpp
)

target_link_libraries(${PROJECT_NAME}_node
  ${catkin_LIBRARIES}
  ${GLOG_LINK_LIB} 
  gflags
  TBB::tbb
)

install(TARGETS ${PROJECT_NAME}_node
  RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)

install(DIRECTORY include/${PROJECT_NAME}/
  DESTINATION ${CATKIN_PACKAGE_INCLUDE_DESTINATION}
  FILES_MATCHING PATTERN "*.h"
  PATTERN ".svn" EXCLUDE
)

install(DIRECTORY launch/
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}/launch
  PATTERN ".svn" EXCLUDE)

install(DIRECTORY config/
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}/config
  PATTERN ".svn" EXCLUDE)

install(DIRECTORY rviz/
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}/rviz
  PATTERN ".svn" EXCLUDE)
