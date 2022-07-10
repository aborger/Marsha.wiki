# TODO
This is a list of todo items that would improve marsha.

## Constrain grasp path
The move interface (marsha/marsha_core/nodes/move_interface.cpp) contains a function called planGrasp on line 268. This function is called by the AI through the plan grasp service to plan and execute a grasp. Currently, the robot moves to a pre-grasp position and the plans any way to move to the grasp position even if it does not follow the vector where the gripper faces the ball. Multiple attempts have been made at constraining it, but none have worked very well.

# Catch varying shaped objects

## Locate different shaped objects.
Some sort of object detection model should be used to find the object in video frames. A mask-rcnn would be great, because a mask is necessary to find which pixels the object is located in. However, this runs at about 3 fps on a jetson nano. The yolo-3-tiny-288 architecture can run at 35.8 fps on a jetson nano, but only provides a bounding box not a mask. Maybe a newer version of yolo provides a mask and has a fast fps on a jetson nano.

## Learn Motion Dynamics of objects.
After a mask of the object is found it can be applied to a 3d point cloud from a depth camera (Ex: Intel Realsense d435). This would create a point cloud of just the object. A small even distribution of points is selected from the 3d point cloud. A [transformer](https://www.youtube.com/watch?v=iDulhoQ2pro) is used to watch each point over a few timesteps and predict the next position for each point. [PointNet++](https://arxiv.org/abs/1706.02413) may be needed to encode the points. Somehow the transformer and a deep reinforcement learning model (Probably [TD3](https://spinningup.openai.com/en/latest/algorithms/td3.html)) are concatenated so the model takes an input from the transformer and decides at what point in the future to grab the object and the transformer predicts the position and orientation at that time. Then [6-DOF GraspNet](https://arxiv.org/abs/1905.10520) uses a [variational autoencoder](https://towardsdatascience.com/understanding-variational-autoencoders-vaes-f70510919f73) to determine how to grasp it. However, instead of randomly generating the latent space of the autoencoder, the TD3 model will learn which latent values produce the best result given the input from the transformer (as rocksat 2022 proved this works). 



