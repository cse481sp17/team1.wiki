# Filesystem Tools  
## rospack  

rospack allows you to get information about packages.  

Usage with find:  

    $ rospack find [package_name]  

Example with find:  

    $ rospack find roscpp  

Rospack also be used to show dependencies for a package:  

    $ rospack depends1 [package_name]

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