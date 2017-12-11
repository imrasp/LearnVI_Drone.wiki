https://dev.px4.io/en/ros/external_position_estimation.html

Be sure to perform the following checks:

1. Before creating the rigid body, align the robot with world x axis

2. Stream over Mavlink and check the Mavlink inspector with Qgroundcontrol, the local pose topic should be in NED

3. Move the robot around by hand and see if the estimated local position is consistent (always in NED)

4. Rotate the robot on the vertical axis and check the yaw with the Mavlink inspector