The [STRANDS project](http://strands-project.eu) is releasing Ubuntu packages for simplified deployment of its software outcomes. Currently, only [ROS Hydro](http://wiki.ros.org/hydro) on [Ubuntu precise](http://releases.ubuntu.com/12.04/) for 64-bit architectures is being supported, but that will be extended to other distributions soon.

# Using the STRANDS repository

This follows the usual Ubuntu way of installing packages.

1. Add the STRANDS key to verify packages: 

   ```curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
1. Add the STRANDS repository: 

   ```sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/building```
1. update your index: 

   ```sudo apt-get update```

1. install any packages you want using `sudo apt-get install <pkg-name>`

# Developing in the STRANDS environment

In order to resolve packages that are _not_ in the official ROS repositories, but in STRANDS' own, you need to make `rosdep` aware of this. Here's the easiest way to do this:

## One time setup on your computer (for your accout)

- Tell ROS to use STRANDS' own ROS index! Put the following in ` ~/.config/rosdistro/config.yaml`:

  ```
index_url: https://raw.github.com/strands-project/rosdistro/strands-devel/index.yaml
  ```
  Now ROS will consult STRANDS' own [distribution.yaml](https://github.com/strands-project/rosdistro/blob/strands-devel/hydro/distribution.yaml), which is the central configuration file listing _all_ packages available for a ROS distribution. Our version is regularly (daily) updated pulling in changes from the official ROS distro, but has our own packages added.



