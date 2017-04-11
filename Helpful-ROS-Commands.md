## Start the Fetch Simulator  
     
    roslaunch fetch_gazebo playground.launch

## Run a package

    rosrun <PackageName> <ScriptName.py>

## Show a message  

    rosmsg show <MessageName>

# Filesystem Tools  
## rospack  

rospack allows you to get information about packages.  

Usage:  

    $ rospack find [package_name]  

Example:  

    $ rospack find roscpp  

## roscd  

roscd allows you to change directory directly to a package or a stack  

Usage:  

    $ roscd [locationname[/subdir]]  

Example:  

    $ roscd roscpp  

## rosls

rosls allows you to ls directly in a package by name rather by absolute path  

Usage:  

    $ rosls [locationname[/subdir]]  

Example:  

    $ rosls applications  