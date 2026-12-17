# Project 3: Control

1. What tradeoffs did varying the Kp gain have on your PD controller’s performance?

Along straight paths, having a low Kp gain worked best since it minimized oscillation once the car was along the line in the correct direction. The car would then stay on the path with minimal departures from the path. However, if the intended path is not a straight line, then having a low Kp value resulted in long wait times before the car would finally adjust back to the path. Therefore, a low Kp value is best suited for paths with minimal variance since it cannot quickly adapt to changes in direction.

Conversely, having a high Kp gain resulted in the car being able to quickly change its heading to get back to the intended path whenever it encountered a turn. A high Kp gain was highly adaptable for variable paths, however it would often overshoot the path by large amounts, resulting in more frequent and severe oscillations.

2. Describe the tuning process for your PD controller. Justify your final gains Kp, Kdand include the controller plots for three reference paths on the default sandbox map (pid_circle.png, pid_left.png, pid_wave.png)

The final gains used was Kp=0.9,Kd=0.5. I began by slowly increasing Kp until the car would consistently overshoot and oscillate across the expected path. Then, I lowered it just until the car only oscillated by small amounts. Once I found this value, I began to experiment with Kd until oscillation fully stopped. After testing several coefficients, we had the best performance with Kd=0.5

![pdcircle](./pid_circle.png)
![pdwave](./pid_wave.png)
![pdleft](./pid_left.png)

3. Describe the lookahead distance tuning process for your Pure Pursuit controller. Justify your final lookahead distance by including the controller plot for the wave reference path on the default sandbox map (pp_wave.png).

We used 0.65 for our lookahead distance. We began with a value of 0.1, but this resulted is perfect half-circle oscillations for the entirety of the run, almost never following the exact path. We then tried a large lookahead value but this resulted in the car taking too long to stabilize along the path. We ultimately landed on 0.65, which takes around one turn of the wave's path to stabilize, but afterwards follows the path pretty well.
![ppwave](./pp_wave.png)

4. Include controller plots on the wave path for cases where the lookahead distance is too small/large (pp_small.png, pp_large.png). Explain the resulting Pure Pursuit behavior.

Low lookahead distances resulted in the car greatly overreacting to any differences in the path, steering sharply away from the expected path whenever a turn is detected. This requires the car to realign itself with the path, creating these half-circle oscillations. When the car has a high lookahead distance, the car does not greatly react to any sudden turn in the path, resulting in a more stable path that closely follows the expected route. However, since the car ignores sudden changes in direction, the car consistenly turned too shallow whenever encountering a change in direction, never matching the intensity of the turn.

![ppsmall](./pp_small.png)
![pplarge](./pp_large.png)


5. How does varying the radius of the circle path affect the robustness of the Pure Pursuit controller?

Having a high radius of the circle path means that the car will always take a more-direct route to the chosen lookahead location. With in an infinitely large radius, the car will drive in a straight line. This means that once the car reaches the lookahead location, it will overshoot, since the car's heading does not match the lookahead state's heading.

Conversely, having too low of a circle radius means that the robot is more likely to overreact to changes in direction, once again using half circle arcs to reach the lookahead position. If the diameter of the circle is shorter than the distance between the car and the lookahead position, then pure pursuit may fail alltogether.

6. Describe the tuning process for the MPC optimization parameters K,T. Justify your final parameters by including the controller plots for the circle, wave, and saw reference paths on the default sandbox map. What makes the saw path so difficult to track?

We began by testing the MPC control method using the parameters K=2,T=1, and distance_lookahead=0.1. With these parameters, the car couldn't anticipate obstances and would immediately crash into any roadblock encountered. 

Next, we tried K=3,T=3,dl=0.05. This time, the lookahead was too high, meaning that the car would again miss obstacles and always crash into them.

After three more tested values, we found the final values of K=10,T=8,distance_lookahead=2. We raised all parameters proportionally, and this resulted in the best performance we achieved below:


![mpccircle](./mpc_circle.png)
![mpcwave](./mpc_wave.png)
![mpcsaw](./mpc_saw.png)

The saw map was the hardest to track since it had the most abrupt and sharp changes in direction out of all three maps. The car is easily able to track the circle and wave maps since they are comprised of curved paths whose turns are more shallow than the maximum steering angle of the car. The turns within the saw map are instantaneous changes in directions, resulting in their angular appearance. Therefore, even with the best control model possible, the car would not be able to follow the path perfectly since the car cannot physically make instantaneous turns as needed. This is why in our testing, the MPC model chooses to begin each turn early, so that the car can reconvene with the path as soon as possible, even if it means never touching each corner.

7. Include controller plots for two reference paths and slaloms of your choice in the slalom_world map.

![mpcslalom1](./mpc_slalom1.png)
![mpcslalom2](./mpc_slalom2.png)


8. In this project, we asked you to implement a very specific MPC cost function that only includes distance and collision terms (and specific weights for the two terms). What other terms might you include, if you were to customize your cost function? (You don’t have to implement this, just describe some ideas.)

If I were to include other terms in the cost function, I would add terms that align with the use case of the robot (car in this case). If I cared about fuel efficiency, I would add a cost term for the total change in direction, prioritizing straight paths that minimally alter the direction of velocity. This would promote the MPC model to minimally intervene so that the car does not overreact to any obstancles encountered. 

Additionally, I would add a cost term that penalizes the robot for moving in the opposite direction of the goal location, or in this case the lookahead position. Although the car may at times need to travel backwards to avoid an obstacle, this would revert the car's progress towards reaching its goal. This cost function would make MPC prioritze obstacle-avoiding paths which more closely align with the original, intended direction of movement.

9. Include a bag file and a screenshot of rviz for the MPC running on the real car with rosrun control path_sender circle --tf_prefix "car/" --speed 1.0 --radius  and rosrun control path_sender wave --tf_prefix "car/" --speed 0.5

Bag files are located within the writeup directory.
![mpc_real_cir](./q10_mpc_circle.png)
![mpc_real_wav](./q10_mpc_wave.png)

10. Include a bag file and a screenshot of rviz for each controller (pid, pp and mpc) running on the real car. See above for the detailed instructions.

Bag files are located within the writeup directory.

PID Control:
![pid_real_cir](./q10_pid_circle.png)
![pid_real_wav](./q10_pid_wave.png)

PP Control:
![pp_real_cir](./q10_pp_circle.png)
![pp_real_wav](./q10_pp_wave.png)

MPC Control:
![mpc_real_cir](./q10_mpc_circle.png)
![mpc_real_wav](./q10_mpc_wave.png)