cmake_minimum_required(VERSION 3.16)
project(PacketAnalyzer VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Threads REQUIRED)

set(COMMON
    src/pcap_reader.cpp
    src/packet_parser.cpp
    src/sni_extractor.cpp
    src/types.cpp
)

add_executable(dpi_simple src/main_working.cpp ${COMMON})
target_include_directories(dpi_simple PRIVATE include)

add_executable(dpi_mt src/dpi_mt.cpp ${COMMON})
target_include_directories(dpi_mt PRIVATE include)
target_link_libraries(dpi_mt PRIVATE Threads::Threads)