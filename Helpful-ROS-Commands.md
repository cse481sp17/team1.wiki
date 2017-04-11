## Start the Fetch Simulator  
     
    roslaunch fetch_gazebo playground.launch

## Run a package

    rosrun <PackageName> <ScriptName.py>

## Show a message  

    rosmsg show <MessageName>  

## Display running ROS nodes  

    rosnode list

## Display info about a specific node  

    rosnode info <node_name>

## Use a package name to run a node within a package

    rosrun [package_name] [node_name]

## Cleaning the rosnode list  

    rosnode cleanup

## Test if a rosnode is up  

    rosnode ping <node_name>

