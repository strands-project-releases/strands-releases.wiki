The [STRANDS project](http://strands-project.eu) is committed to release its outcomes as open source. 
![github](https://camo.githubusercontent.com/82b228a3648bf44fc1163ef44c62fcc60081495e/68747470733a2f2f73332e616d617a6f6e6177732e636f6d2f6769746875622f726962626f6e732f666f726b6d655f6c6566745f7265645f6161303030302e706e67)

Nearly all our software outcomes are available from our [github organisation](https://github.com/strands-project). 
To ease use by others and simply installation, we are releasing Ubuntu binary and source packages for most of our software development. 
STRANDS software is mostly based on [ROS](http://www.ros.org/) with currently [ROS Hydro](http://wiki.ros.org/hydro) on [Ubuntu precise](http://releases.ubuntu.com/12.04/) and [ROS Indigo](http://wiki.ros.org/indigo) on [Ubuntu trusty](http://releases.ubuntu.com/14.04/) being officially supported by STRANDS.
While some more mature packages are directly released in to the ROS universe, most of our software is hosted on our repositories. The binary packages we host ourselves are for 64-bit architectures (`amd64`) only, due to limited capacity of our own build farm. Please note, that not all STRANDS packages are yet available on both ROS distributions. Check this [up-to-date report](https://lcas.lincoln.ac.uk/jenkins/job/repositories_report/lastSuccessfulBuild/artifact/repo.html) for details about packages hosted by us.

Check out our [STRANDS Release Status Reports](https://github.com/strands-project-releases/strands-releases/wiki/STRANDS-Release-Status)
# Using the STRANDS repository

This follows the usual Ubuntu way of installing packages.

1. Add the STRANDS key to verify packages: 

   ```curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
1. Add the STRANDS repository: 

   ```sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release```
1. update your index: 

   ```sudo apt-get update```

1. install any packages you want using `sudo apt-get install <pkg-name>`


## A few useful packages to install

1. The MORSE Simulator package (including blender and the correct python version): `sudo apt-get install morse-blender-2.65-py-3.3`
1. STRANDS simulation environment: `sudo apt-get install ros-hydro-strands-morse`
1. Drivers for the SCITOS robot: `sudo apt-get install ros-hydro-scitos_drivers`
1. A remote control for the robot using a GamePad: `sudo apt-get install ros-hydro-scitos-teleop`

More to come soon!


***

__DISCLAIMER: If you just want to use STRANDS software, no need to read further than this. _You are ready to go!_ The following is for people who want to develop and release STRANDS software.__

***

# Developing in the STRANDS environment

In order to resolve packages that are _not_ in the official ROS repositories, but in STRANDS' own, you need to make `rosdep` aware of this. Here's the easiest way to do this:

## One time setup on your computer (for your accout)

1. Tell ROS to use STRANDS' own ROS index! Put the following in ` ~/.config/rosdistro/config.yaml`:

  ```
index_url: https://raw.github.com/strands-project/rosdistro/strands-devel/index.yaml
  ```
  Now ROS will consult STRANDS' own [distribution.yaml](https://github.com/strands-project/rosdistro/blob/strands-devel/hydro/distribution.yaml), which is the central configuration file listing _all_ packages available for a ROS distribution. Our version is regularly (daily) updated pulling in changes from the official ROS distro, but has our own packages added.
1. Tell ROS to also resolve dependencies also using STRANDS' own rosdep file, by running

  ```
sudo curl -o /etc/ros/rosdep/sources.list.d/50-strands.list https://raw.githubusercontent.com/strands-project/rosdistro/strands-devel/rosdep/sources.list.d/50-strands.list
  rosdep update
  ```

## Releasing to the STRANDS Ubuntu Repository

If no version of your reposiory has ever been released yet, get in touch with marc@hanheide.net (or if you are a STRANDS member read [this](https://github.com/strands-project/strands_management/wiki/STRANDS-release-procedures#releasing-a-repository-eg-mongodb_store-for-the-first-time))

1. Make sure you have configured your system to use the STRANDS ROS index (see [above](#one-time-setup-on-your-computer-for-your-accout)).
1. simply follow this [simple guide](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#bloom.2BAC8-Tutorials.2BAC8-PrepareUpstream.Preparing_the_Upstream_Repository) to prepare your upstream repository. Usually this involved the following steps:
  1. `catkin_generate_changelog` to generate Debian Changelogs form git log
  1. `git commit -a -m "updated Changelogs"` to commit the new logs
  1. `catkin_prepare_release` to bump the version number and tag the source with it (with `--bump {major|minor|patch}` to choose which version part to increase)
1. run `bloom-release` as described [here](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#Release_the_catkin_Package), usually something like this: `bloom-release mongodb_store -t hydro -r hydro` with `hydro` replaced by `indigo` where needed and `mongodb_store` replaces with the name of you repository as configured in https://github.com/strands-project/rosdistro

## Release to the official ROS rosdistro

__Disclaimer: Usually you don't do this, but the software management team will release version that are considered stable to the official repos__

Same steps as above, but the `bloom-release` command needs another environment variable to be defined: 

```
ROSDISTRO_INDEX_URL=https://raw.github.com/ros/rosdistro/master/index.yaml bloom-release mongodb_store -r hydro -t hydri
```
  