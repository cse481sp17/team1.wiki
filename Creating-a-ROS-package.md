[tutorial link](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)

Change to the source space directory of the catkin workspace  

    $ cd ~/catkin_ws/src

Now use the catkin_create_pkg script to create a new package which depends on std_msgs, roscpp, and rospy  

    $ catkin_create_pkg <package_name> std_msgs rospy roscpp

This creates a package which contains a package.xml and a CMakeLists.txt, which have been partially filled out with the dependencies given  

Now you need to build the packages in the catkin workspace  

    $ cd ~/catkin_ws
    $ catkin_make

After the workspace has been built it has created a similar structure in the devel subfolder as you usually find under /opt/ros/$ROSDISTRO_NAME.  

To add the workspace to your ROS environment you need to source the generated setup file:

    $ . ~/catkin_ws/devel/setup.bash  

## Customizing a package  

# Adding more dependencies  

In package.xml, you will find <build_depend></build_depend> and <run_depend></run_depend> tags for the current project dependencies. To add more, just add lines for the new dependencies.  

