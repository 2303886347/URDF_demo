# urdf_demo

ROS 2 Humble 示例功能包，包含一个最小模型、一个固定三连杆模型和一个单轴可动机械臂模型。

## 使用方法

将 `urdf_demo` 放入 `~/ros2_ws/src`，然后执行：

~~~bash
source /opt/ros/humble/setup.bash
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-select urdf_demo
source install/setup.bash
~~~

显示固定模型：

~~~bash
ros2 launch urdf_demo rviz_view.launch.py
~~~

显示可动模型：

~~~bash
ros2 launch urdf_demo joint_view.launch.py
~~~

结构校验：

~~~bash
check_urdf src/urdf_demo/urdf/simple_demo.urdf
check_urdf src/urdf_demo/urdf/articulated_demo.urdf
~~~
