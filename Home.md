The [STRANDS project](http://strands-project.eu) is releasing Ubuntu packages for simplified deployment of its software outcomes. Currently, only [ROS Hydro](http://wiki.ros.org/hydro) on [Ubuntu precise](http://releases.ubuntu.com/12.04/) for 64-bit architectures is being supported, but that will be extended to other distributions soon.

# Using the STRANDS repository

This follows the usual Ubuntu way of installing packages.

1. Add the STRANDS key to verify packages: 

   ```curl http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
1. Add the STRANDS repository: 

   ```sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/building```
1. update your index: 

   ```sudo apt-get update```

1. install any packages you want using `sudo apt-get install <pkg-name>`