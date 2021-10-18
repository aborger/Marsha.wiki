## The following are the files responsible for editing controllers:

### ar3.srdf
This file edits groups, group states, and link collisions.

### controllers.yaml
This file lists the controllers that are used from ar3_gazebo_controllers. 

### ar3_gazebo_controllers.yaml
This file creates the controllers and configures them.

## Here is a layout of the ar3 package

* Single Arm
  * AR3_gazebo_bringup.launch
    * load ar3_gazebo_controllers
    * controller spawner
    * robot_state_publisher
    * spawn_urdf
  * ar3_moveit_bringup.launch
    * planning_context.launch
      * load joint_limits
      * load kinematics
    * move_group.launch
      * planning_pipeline.launch
      * trajectory_execution.launch
        * ar3_moveit_controller_manager.launch
          * load left/right controllers
      * move group
    * rviz.launch
  * move_interface
  * state_machine