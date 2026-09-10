cmake_minimum_required(VERSION 3.10)
project(chatroom CXX)

# ===== 全局编译选项 =====
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# ===== 依赖库查找（hiredis + sqlite3）=====
# 缺失时安装：sudo apt install -y libhiredis-dev libsqlite3-dev
find_package(Threads REQUIRED)
find_path(HIREDIS_INCLUDE_DIR hiredis/hiredis.h)
find_library(HIREDIS_LIBRARY NAMES hiredis)
find_path(SQLITE3_INCLUDE_DIR sqlite3.h)
find_library(SQLITE3_LIBRARY NAMES sqlite3)

# ===== 主程序：聊天室服务器 =====
add_executable(server server.cpp)
target_include_directories(server PRIVATE ${HIREDIS_INCLUDE_DIR} ${SQLITE3_INCLUDE_DIR})
target_compile_options(server PRIVATE -O2 -Wno-stringop-overread)
target_link_libraries(server PRIVATE ${HIREDIS_LIBRARY} ${SQLITE3_LIBRARY} Threads::Threads)

# ===== 可选：引擎单元测试（无第三方依赖）=====
# 自动发现 *_engine_test.cpp（如 chess_engine_test.cpp），后续新增引擎测试无需改配置
file(GLOB ENGINE_TEST_SRCS CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/*_engine_test.cpp)
foreach(test_src ${ENGINE_TEST_SRCS})
  get_filename_component(test_name ${test_src} NAME_WE)
  add_executable(${test_name} ${test_src})
  target_compile_options(${test_name} PRIVATE -O2)
  message(STATUS "已添加引擎测试: ${test_name}")
endforeach()

# ===== 可选：安装规则（make install 复制到服务器目录）=====
if(CMAKE_INSTALL_PREFIX)
  install(TARGETS server RUNTIME DESTINATION .)
endif()

message(STATUS "hiredis include: ${HIREDIS_INCLUDE_DIR} / lib: ${HIREDIS_LIBRARY}")
message(STATUS "sqlite3 include: ${SQLITE3_INCLUDE_DIR} / lib: ${SQLITE3_LIBRARY}")
if(NOT HIREDIS_LIBRARY OR NOT SQLITE3_LIBRARY)
  message(WARNING "未找到 hiredis 或 sqlite3，请先安装：sudo apt install -y libhiredis-dev libsqlite3-dev")
endif()
