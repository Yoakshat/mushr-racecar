# Project 2: Localization

Replace this with your own writeup! Please place all figures in this directory.

1. In the motion model plot, why are there more particles within a 10cm radius of the noise-free model prediction in Figure 2 than Figure 3?

There are more particles within a 10cm radius of the noise-free model prediction in Figure 2 than Figure 3 because the motion used to create Figure 2 creates less change than the motion used to make Figure 3. In Figure 2, the car has a velocity of 1 with a change in time of 0.1. In Figure 3, the car has a velocity of 3 and a change in time of 0.5. Because the car is travelling for much longer in Figure 3 before taking a prediction, the uncertainty is far greater. Therefore, fewer particles will land neair the prediction's mean.

2. Include mm1.png, mm2.png, and mm3.png, your three intermediate motion model plots for control . Use them to explain your motion model parameter tuning process. For each plot, explain how it differs from Figure 3, and how you changed the parameters in response to those differences. The last plot should reflect your final tuned parameters.

![mm1](./mm1.png)

mm1.png, generated using: 
  vel_std:    0.05
  delta_std:  0.5
  x_std:      0.05
  y_std:      0.05
  theta_std:  0.05
Compared to the expected figure, this graph has far more variation in both angles and position. To become closer to the expected results, I will decrease the deviation in x,y and theta.

![mm2](./mm2.png)

mm2.png, generated using:
  vel_std:    0.05
  delta_std:  0.5
  x_std:      0.01
  y_std:      0.01
  theta_std:  0.02
Although this iteration has variation more closely matching the expected figure, there is too much variation at the starting step and measurement. This means that more noise should be added to the control step and less to the measurement step.

![mm3](./mm3.png)

mm3.png, generated using:
  vel_std:    0.02
  delta_std:  0.095
  x_std:      0.01
  y_std:      0.01
  theta_std:  0.05
This was the closest I was able to get to the expected figure. Variation is a little too wide in both angles and position, but overall it matches fairly closely. If I wanted to finetune it further, I would decrease x_std and y_std.

3. What are the drawbacks of the sensor model’s conditional independence assumption? How does this implementation mitigate those drawbacks? (Hint: we discussed this in class, but you can look at LaserScanSensorModelROS for the details.)

The drawbacks of this assumption is that then all the sensor likelihoods get multiplied together. P(z | x, m) = product of all P(zi | x, m). 
This means if even one P(zi | x,m) is really small, it can make the likelihood of x (our state) really small. This leads to our model being 
overconfident and particles in one very tight area (if we're wrong, our particle filter will collapse). Our implementation mitigates these drawbacks by sampling every nth ray instead of all the rays (some beams may hit the same thing/wall; we want to avoid doubling/tripling... same evidence). We also make sure it's hard for a few set of particles to dominate: we raise their particle weight to a power < 1, so it smooths out the weight distribution and gives other particles a chance to survive.

4. Include sm1.png, sm2.png, and sm3.png, your three intermediate conditional probability plots for P(zk|zk*). Document the sensor model parameters for each plot and explain the visual differences between them.

![sm1](./sm1.png)
![sm2](./sm2.png)
![sm3](./sm3.png)

sensor_params:
  hit_std:    1.0
  z_hit:      0.5
  z_short:    0.05
  z_max:      0.05
  z_rand:     0.5

  sensor_params:
  hit_std:    2.5
  z_hit:      0.25
  z_short:    0.25
  z_max:      0.05
  z_rand:     0.5


5. Include your tuned sensor model likelihood plot for the robot positioned at state (-9.6, 0.0.-2.5) in the maze_0 map.
![q5](./q6.png)

6. Include your particle filter path plot for your 60-second drive through CSE2.

![particlefilter](./particlefilterplot.png)

7. Include your bagfile recording of the particle filter running on the car in the writeup directory.