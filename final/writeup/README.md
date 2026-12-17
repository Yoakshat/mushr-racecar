# Final Project

1. What controller type did you choose to use for path following with multiple waypoints (pid, pp, mpc)? Why did you choose this controller type?

We used MPC for path following with multiple waypoints. We originally tried our PID controller, but it followed the path more loosely than our MPC controller. We believe this is because our MPC was better-tuned during project 3, since we spent lots of time tuning it in order to pass the live demo for project 4. Additionally, this could just be a limitation of PID, since PID is model-agnostic unlike MPC. Furthermore, since our car's computer was easily able to keep up with the speed of the car, we could increase the number of trajectories sampled without hitting compute barriers.

Both models were able to complete the circuit, but MPC followed the path more closely.

2. What roadmap parameters did you use for planning (num_vertices, connection_radius, curvature)? Why did you choose these parameters?

We utilized the default parameters provided for planning, particularly 1000 vertices, a connection radius of 20, and a curvature of 1. We were planning on experimenting with these values, but our car was able to complete the circuit on the first try without running into any obstacles.

Additionally, since the competition's stopwatch does not begin until planning concludes and the car starts moving, we were not incentivized to reduce the number of vertices or connection radius to obtain fast planning speeds.

There were a few times where our car drove too closely to the column in the center of the room. We experimented with fewer, sparser vertices so that the proposed plan does not drive as closely to the column. This worked as intended, but we were able to better avoid the column by following the MuSHR car tuning guide.

3. What was the most difficult part of making your code work with multiple waypoints?

The most difficult part of making our code work with multiple waypoints was retuning our MPC to compensate for the car's faster speed. we first tried running at double the original speed (2 m/s), but our MPC was not able to keep up and continue to control the car at this speed. We had to decrease the number of trajectories sampled as well as the number of steps into the future tested in order to speed up the controller's compute.

This also prompted us to follow the Jetson optimization guide, which also helped allviate this issue.


Here is a screenshot from our passing demo. The bag recording is saved in the writeup drirectory as "final_demo.bag".
![demo](./final_demo.png)
