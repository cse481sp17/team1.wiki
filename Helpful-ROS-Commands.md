## Start the Fetch Simulator  
     
    roslaunch fetch_gazebo playground.launch

## Run a ROS [package](https://github.com/cse481sp17/team1/wiki/Creating-a-ROS-package)

    rosrun [package_name] [script_name]

## Show a message  

    rosmsg show [message_name]  

## Show the data published on a ROS [topic](https://github.com/cse481sp17/team1/wiki/ROS-Topics)  

    rostopic echo [topic]

## Display running ROS [nodes](https://github.com/cse481sp17/team1/wiki/ROS-Nodes)

    rosnode list

## Show a dynamic graph of what is going on with the system

    rosrun rqt_graph rqt_graph

![graph](https://i.gyazo.com/01fbc9b30dee600b9476395c752a1277.png)