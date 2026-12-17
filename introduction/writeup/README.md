# Project 1: Introduction

Replace this with your own writeup!

1. Define in your own words what a node, topic, publisher, and subscriber are and how they related to each other.
Nodes are individual processes running within the ROS workspace. They can communicate with each other, and every node is registered under a ROS Master.
Topics are similar to environment variables which can be read and written to by publishers and subscribers within nodes. They are the medium in which nodes communicate with each other. Messages within Topics may be a variety of data types, including strings and integers.
Publishers are classes used within nodes to write messages and store them under a Topic. Publishers are able to queue messages and deliver them to a topic in order. Publishers are how nodes outwardly communicate with other nodes.
Subscribers are classes used within nodes for reading messages present within a Topic. They retrieve the data stored in the Topic's message and can use it for whatever local processes the node is running. Subscribers are how nodes recieve information from other nodes.
Nodes are individual processes running in ROS, and use Topics as a medium to communicate with other nodes. Nodes call on Publishers and Subscribers to interact with Topics to send and recieve data.

Topics are environmental variables that are public and viewable by all of the ros 
2. What is the purpose of a launch file?
Launch files allow users to start several ROS nodes at once. They allow users to specify required arguments, or provide default arguments otherwise. The file lets the writer specify which arguments are used as parameters for which nodes as well. Lastly, launch files can also start up a ROS master and specify its relationship to each of the ROS nodes. The purpose of launch files is to compact the number/size of terminal commands needed to begin a ROS operation.

3. Include the RViz screenshot showing the new map.
![cse2](./newmappng.png)

4. Include your runtime_comparison.png figure for the different norm implementations.
![runtime](./runtime_comparison.png)

5. Include the locations.png and distances.png figures for the plan figure_8.txt.
![d1](./distance_1.png)
![l1](./location_1.png)

6. Include the locations.png and distances.png figures for the plan tight_figure_8.txt.
![d2](./distance_2.png)
![l2](./location_2.png)

7. Optional: Include your own plan file, any code you wrote to generate it, and the resulting locations.png figure.