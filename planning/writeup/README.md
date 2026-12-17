# Project 4: Planning

1. Include the A* shortest path figure on map2.txt between (252, 115) and (350, 350), with 600 vertices and a connection radius of 100.

![Q2map](./Q2.png)

2. Holding the number of vertices constant at 600, vary the connection radius when computing the shortest path on map2.txt. For each experiment, report the radius, path length, and planning time. Explain any variation. (You may find a table useful for summarizing your findings.)

Radius: 90
Path length: 362.88692665140957
Planning time: 1.5263855457305908

Radius: 80 
Path length: 362.9078053764987
Planning time: 1.373802661895752

Radius: 70
Path length: 362.97329826568216
Planning time: 0.9449269771575928

Radius: 61 (lowest possible while still passing)
Path length: 363.068415217045
Planning time: 0.6496944427490234

Radius: 200
Path length: 362.88669499958723
Planning time: 6.930966854095459

With higher connection radii, the sampler is able to find a greater number of edges connecting the vertices. This leads to longer compute times since more edges must be evaluated, but may lead to shorter optimal paths since there are more total paths available. When the connection radius is too small, there are not enough edges to even reach the goal, since only short edges between vertices are considered. The lowest connection radius which still found a path to the goal was 61, and it had the fasted planning time since there were so few edges.

3. Holding the connection radius constant at 100, vary the number of vertices when computing the shortest path on map2.txt. For each experiment, report the number of vertices, path length, and planning time. Explain any variation. (You may find a table useful for summarizing your findings.)

Vertices: 580
Path length: 362.88692665140957
Planning time: 2.3776025772094727

Vetices: 560
Path length: 362.88692665140957
Planning time: 1.7110185623168945

Vertices: 550
Path length: 362.88692665140957
Planning time: 1.6134388446807861

Vertices: 541 (lowest possible while still passing)
Path length: 362.88692665140957
Planning time: 1.5835833549499512

Vertices: 1200
Path length: 356.3329847638013
Planning time: 9.483154058456421

With more vertices, there are more edges to consider for reaching the goal. Planning time increased proportionally to the number of vertices, with a staggering wait time of 9.4 seconds when using 1200 vertices. When there are too few vertices (starting at 540 vertices), the vertices are too spare to find a path to the goal. This could be possibly corrected by increasing the connection radius or adding more vertices.

4. Use the previous experiments to choose a number of vertices and connection radius for map2.txt. Compute the shortest path with A* and Lazy A*. Report the path length, planning time, and edges evaluated. Explain any variation.

Vertices: 800
Radius: 100

A* Performance:
Path length: 356.3329847638013
Planning time: 3.254509449005127

Lazy A* Performance:
Path length: 356.3329847638013
Planning time: 0.45777177810668945

As shown above, both planning strategies result in the same optimal path, but Lazy A* finds it much faster. This is because, as shown in class, Lazy A* increases memory usage to find the most optimistic path using "ghost amoeba", only to then use an edge selector to prune edges from the pool of possible edges. This results in far fewer checks for edge validity, which take up the majority of planning time.

5. Compare the time spent on planning and shortcutting on map1.txt. Describe qualitatively how the paths differ.

Performance:
Path length: 12.960450156532826
Planning time: 0.003031015396118164
Shortcut length: 12.591492106547538
Shortcut time: 0.011029720306396484

The shortcut path length is significantly shorter, skipping the traversal of several vertices which are visited in the standard path. Whereas the regular path traverses six vertices to reach the goal, the shortcut path traverses two. I think that this shortcut path could be achieved without shortcutting by setting the connection radius to a far greater amount, therefore simulating the shortcutting process. The shortcut path also comes much closer to the obstacles, almost grazing them. Our shortcutting plot matches the example figure in the Project outline.

Finding possible shortcuts took far longer than finding the original path. This is possibly because the earlier optimization of only acknowledging edges below a certian radius does not apply to shortcutting, so it considers paths between all vertices searched within the path provided.

6. Holding the number of vertices and connection radius constant at 40 and 4 respectively, vary the curvature at 3, 4.5, 9, and 15 when computing the shortest path on map1.txt. Include plots of the computed paths for each curvature. Describe qualitatively how the paths differ, and quantitatively compare the path lengths.

Curvature 3: 
![curve3](./curvature3.png)

Curvature 4.5: 
![curve4.5](./curvature4.5.png)

Curvature 9: 
![curve9](./curvature9.png)

Curvature 15: 
![curve15](./curvature15.png)

The higher that the curvature value got, the more the paths went from vertex to vertex without any arcs in the path. With low curvatures, the robot would make sweeping turns gradually. With high curvatures, the robot would go in a straight line to the next vertex, turn very sharply, and then go in a straight line to the next vertex. With a curvature of 15, it was hard to see any arcs in the plot, and the plot looked more like an R2Problem that disregarded orientation.

When planning with a curvature of 3, the model achieved a path length of 16.09. When planning with a curvature of 15, the model achieved a path length of 13.21, which is much shorter. This is because the robot does not need to go out of its way to perform a larger turn and reorientate, allowing the robot to stay closer to each edge.

7. The minimum and maximum steering angles used by MPC are -0.34 and 0.34 radians respectively. Knowing that the distance between the axles is 0.33 meters, what is the maximum curvature for the MuSHR car? (Hint: think about the kinematic car model.)

Since the curvature is defined as inverse of arc radius. The maximum curvature corresponds to minimum arc radius. Since the arc radius is $L/\tan\delta$. The minimum arc radius would be $L/\tan\delta_{\text{max}} = 0.33/\tan(0.34) \approx 0.9329$. Thus, maximum curvature is $\approx 1/0.9329 \approx 1.072 \mathrm{m^{-1}}$

8. Include an RViz screenshot of the MuSHR car tracking a path in maze_0, as well as the parameters you used to construct the roadmap.

RViz screenshot:
![mazeplan](./mazeplanning.png)

Roadmap parameters:
roslaunch planning planner_sim.launch map:='$(find cse478)/maps/maze_0.yaml' num_vertices:=1000 connection_radius:=10 curvature:=1

9. Include an RViz screenshot of the MuSHR car tracking a path in cse2_2, as well as the parameters you used to construct the roadmap.

![cse2plan](./csemap2planning.png)

Roadmap parameters:
roslaunch planning planner_sim.launch map:='$(find cse478)/maps/cse2_2.yaml' num_vertices:=1500 connection_radius:=10 curvature:=1 initial_x:=16 initial_y:=28

10. If you retuned either the particle filter or MPC, describe why you thought it was necessary and how you chose the new parameters.

We did not need to retune the particle filter or MPC control model since we were satisfied with the initial performance.

11. Demo (ROS bag): Run the planner with a controller of your choice and particle filter in real.

The ROS bag of the demo is stored in writeup/demorecording2.bag. Ran using MPC and the standard particle filter, using the roadmap params of num_vertices:=1000 connection_radius:=20 curvature:=1.

Extra credit
![extra_credit](./ec.png)
$\eta$: Higher means we sample a further point, this could mean making more progress at each step. Thus, higher $\eta$ contributes to faster convergence. However, if it's too high, this could cause overshooting, which makes solution longer. For lower, vice versa.
$bias$: Higher bias also contributes to convergence. But if it's too high, it could cause take more iterations because it could get stuck and tried to find a way out of that with less samples as more weights put on final goal. As a result, solution might not be found within bound of iterations.. Lower bias means more conservative search.


![demo1](./demoscreenshot.png)
![demo2](./demoscreenshot2.png)
