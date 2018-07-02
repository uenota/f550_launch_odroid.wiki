## About Launch File
The original launch file can be found [here](https://github.com/tu-darmstadt-ros-pkg/hector_slam/blob/catkin/hector_mapping/launch/mapping_default.launch).

### TF Frame
The following tutorial will help to modify launch file.
- http://wiki.ros.org/hector_slam/Tutorials/SettingUpForYourRobot

In this case, odom_frame and base_frame should be the same like the following because our platform does not provide odometry.
```xml
<param name="base_frame" value="fcu" />
<param name="odom_frame" value="fcu" />
```

### "use_tf_pose_start_estimate"
The parameter is not documented [here](http://wiki.ros.org/hector_mapping#Parameters).

The error like the following will be thrown by [this code](https://github.com/tu-darmstadt-ros-pkg/hector_slam/blob/a5ac94ba87654664b105520d0641647c95509b6b/hector_mapping/src/HectorMappingRos.cpp#L284) when use_tf_pose_start_estimate parameter is set to true.
```
Transform from map to fcu failed
```

Setting the parameter to false will solve this error.

The following answer helps to understand this parameter.
> The (undocumented) "map_with_known_poses" parameter can be used together with the "use_tf_pose_start_estimate" parameter set to true to perform mapping with known poses. That is, there is no localization performed, instead a map is created based on the provided tf data. So that´s probably not what you want.

https://answers.ros.org/question/185496/modify-position-in-hector_mapping-code/

### "use_tf_scan_transformation"
There are also undocumented paramter named use_tf_scan_transformation.

> That parameter is undocumented for a reason ;) and basically only meant for debugging. If set to false, the LIDAR scan is not transformed using tf and just used as is for mapping (should work if it is parallel to the ground plane all the time and fail quickly if it experiences roll/pitch motion). 

https://answers.ros.org/question/48778/hector-slamsick-use_tf_scan_transformation-true-or-false/

## Reference
- https://answers.ros.org/question/236544/what-does-use_tf_scan_transform-parameter-in-hector-slam-represent/


