# Pure Pursuit
Pure Pursuit is an algorithm for making a robot follow a path. There is also a Path Drawing application, which is used to create the paths for the robot to follow.

## Table of Contents
* [Purpose of this Guide](#purpose-of-this-guide)
* Pure Pursuit
  * Detailed Walkthrough of Code
  * List of VIs
  * Tuning Tips
* Path Drawer
  * Description of Path Drawer
  * List of VIs
  * Creating Tips


## Purpose of this Guide
The purpose of this guide is to explain Pure Pursuit to YOU, the user, so that you can understand and make this code work on you robot.

## Pure Pursuit
The pure pursuit algorithm is extremely robust. It doesn't matter if your tuning numbers are a bit off, as long as you have accurate odometry your robot will be able to follow the path.

The bare-bones algorithm takes in the `path`, the `robot's location`, the `velocity` to travel, the `wheelbase` of the robot, and the `lookahead distance`. The robot finds the point on the path that is ahead of it by the `lookahead distance`, the `lookahead point`. It calculates the `curvature` of the arc it needs to travel to get from the `robot's location` to the `lookahead point`. From this `curvature`, the `wheelbase`, and the `target velocity`, it calculates the `target velocity` for the left and right wheels. A `PIDF controller` is used to get the wheels to the `target velocity`. 20ms pass, the robot moves forward a fraction of an inch, a new lookahead point is found, and the algorithm continues until the robot reaches the end of the path.

### Detailed Walkthrough of Code
The following is a description of the implementation of the algorithm. All VIs are described in more detail in the Description of VIs section. Our code was implemented using LabVIEWs Command and Control Framework, however the underlying algorithm can be used in either framework. 

#### Code that Runs Once
The **Drive Path** VI command is used to start the algorithm. It takes in the specifications of the path to follow. It sends this data to the **Drive Controller**.

In the **Drive Controller**, a loop separate from the main control loop runs at 50Hz. It uses **EncodersGyroToXY** to keep track of the XY location of the robot. The loop also calculates the velocity of the left and right wheels. It sends the robot's `XY location`, `angle`, and `left/right wheel velocities` to the main controller so the algorithm can use them. The loop resets the measured XY Location and gyro angle when autonomous starts. It sets the XY location to one of the 4 preset locations for autonomous that is selected on the Dashboard, and it sets the gyro to 0. 

When running the Pure Pursuit algorithm, the main control loop runs at 50Hz. The **PurePursuit** VI executes the algorithm. It takes in the `path data`, the data about the `state of the robot`, a `reset` signal, and `PIDF gains` for left/right wheel velocity. It outputs a boolean saying when the robot is done the path. 

`Reset` should be true on the first iteration of the **PurePursuit** VI. This is done by testing if the iterations of the Drive Path command == 0. Command iterations is given by the Command and Control framework. 
When `Reset` is true, the algorithm reinitializes the feedback nodes used in **RateLimiter**, **FindLookaheadPoint**, **FindClosestPoint**, and **CalcLeftRightVelocities**. When `Reset` is true, things about the path that are needed but are not given to **Drive Path** command VI are calculated and stored in a feedback node. Currently, what is calculated is the target velocity for each point along the path. This target velocity is lower when the path has a high curvature.

By taking in lumps three points in the path and feeding them to **CalcCircleWithThreePoints** it finds the curvature of the path at each point. This is multiplied by a constant to get the target velocity at each point. These target velocities are fed into **CalcMaxVelAtPoints**, along with the maximum velocity and acceleration. 
**CalcMaxVelAtPoints** works backwards and adjusts the velocity at each point so they obey the max acceleration and velocity limits. It does not traverse the path forward, as limiting acceleration in this direction is handled by a **RateLimiter** on target velocity.



#### Code that Runs Repeatedly
 


