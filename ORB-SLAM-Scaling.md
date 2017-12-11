1. monocular slam can only determine the pose up to a certain scale, ORB-SLAM gives each time different result (different scale)
2. has only one map in memory, the world map, it progressively constructs starting in initialization.
3. LoopClosing only recognizes visited places and adjust their position and scale automatically
4. loop closing actually works on 7 degree of freedom (7DOF), 6 for pose and an extra one for scale
5. monocular slam determines the map up to a certain scale, which actually means that the whole resulted map is only correct up to a certain scale, but when having two keyframes and performing loopClosing, it is able to adjust the scale and align them (I first ignore the drifting problem).
6. Unless giving some kind of external reference for scale estimation, ORB-SLAM is not true scale.
7. Camera.bf is the horizontal focal length (in pixels) multiplied by the baseline (in meters).
8. DepthMapFactor is a scale factor that multiplies the input depthmap (if needed) if you are using a RGB-D camera. This is used in the TUM RGB-D dataset.
9. orbslam will use the velocity of last 2 frames, this influence may be remained after changing a direction cause the scale of distance changed obviously after turning to east. Removing remove the utilizing of velocity can solve this (https://github.com/raulmur/ORB_SLAM/issues/25)
10. 