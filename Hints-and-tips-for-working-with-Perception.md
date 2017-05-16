What to run:

1. roscore

2. gazebo

3. rosrun rviz rviz (add a PointCloud2 and a Marker)

4. roslaunch fetch_api move_group.launch

5. To create a topic /mock_point_cloud with some .bag file, do 'rosrun applications pointcloud_demo ~/data/<something.bag>'

6. To verify that /mock_point_cloud is up, in rviz, set PointCloud2 to /mock_point_cloud or use rostopic echo /mock_point_cloud (this will print a ton of numbers)

7. To run our perception demo, do 'rosrun perception point_cloud_demo cloud_in:=mock_point_cloud' (replace mock_point_cloud with the camera if we are using the real robot (BUT the robot's camera switches the z and x axes, so this will mess up any previous cropping))


How to save a new point cloud from the robot:

1. setrobot astro

2. rosrun perception save_cloud ~/data/<somenewname.bag>

What if I want to see the cloud before saving? then between steps 1 and 2, run rviz and add a PointCloud2 with the head_camera as the topic


