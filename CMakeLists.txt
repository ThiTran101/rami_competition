cmake_minimum_required(VERSION 3.10)
project(rami_competition)

find_package(catkin REQUIRED COMPONENTS
  stonefish_ros
  std_msgs
  #cola2_msgs
)

catkin_package(
    INCLUDE_DIRS
    LIBRARIES
    CATKIN_DEPENDS stonefish_ros std_msgs #cola2_msgs
)

include_directories(${catkin_INCLUDE_DIRS})

#add_executable(rami_competition_node src/rami_competition_node.cpp)
#target_link_libraries(rami_competition_node ${catkin_LIBRARIES})


