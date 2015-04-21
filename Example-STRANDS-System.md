This page will get you up and running with an instance of the core STRANDS system running in simulation. If you encounter errors, please report them in [the issue tracker](https://github.com/strands-project-releases/strands-releases/issues).

## Software Installation

Follow the [software install instructions](https://github.com/strands-project-releases/strands-releases/wiki#using-the-strands-repository) to get everything you need for the basic system. The command `sudo apt-get install ros-indigo-strands-desktop` should get you everything you need for the steps on this page. If not, please [report it](https://github.com/strands-project-releases/strands-releases/wiki#using-the-strands-repository).



## Running the System

### Database

Many of our packages rely on the [mongodb_store](http://wiki.ros.org/mongodb_store) database packate. You therefore need to start this prior to the rest of the system. The first time you run it, you need to create a directory to hold the data. This can be shared across multiple systems, or you can use one for each system you build. 

One time setup, with `$DATA_DIR` being where you're storing your databases:

```bash
mkdir $DATA_DIR/strands_sim_example
```

Launch the database

```bash
roslaunch mongodb_store mongodb_store.launch db_path:=$DATA_DIR/strands_sim_example
```

### Simulation

The following launches a simulation of a [SCITOS A5](http://metralabs.com/index.php?option=com_content&view=article&id=67&Itemid=66) in the [MORSE simulator](http://www.openrobots.org/morse/). The map is based on the lower ground floor of the [School of Computer Science, University of Birmingham](http://www.cs.bham.ac.uk).

```bash
roslaunch strands_morse bham_cs_morse.launch
```

### Topological Map Creation

The STRANDS navigation system relies on continuous navigation (using movebase) and higher-level topological navigation. We have already created a topological map for the Birmingham simulation environment. You add this to the database as follows (assuming you have already launched `mongodb_store` as above). 

```bash
rosrun topological_utils insert_map.py $(rospack find strands_morse)/bham/maps/cs_lg_sim.tplg/maps/aaf_sim.tmap cs_lg_sim cs_lg_sim
```


If you wish to create your own topological map, follow [the topological navigation README](https://github.com/strands-project/strands_navigation/tree/indigo-devel/topological_navigation)/


