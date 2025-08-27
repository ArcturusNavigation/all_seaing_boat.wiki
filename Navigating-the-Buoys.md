Now that you have learned the basics of ROS 2, Let's apply what we learned to solve a simplified version of a real Roboboat task named Follow the Path. The objective of Follow the Path is to traverse a predefined path marked by red and green buoys (you can learn more about this task [here](https://robonation.gitbook.io/roboboat-resources/section-3-autonomy-challenge/3.2-task-descriptions#id-3.2.2-task-2-mapping-migration-patterns-follow-the-path)). 

Let's start by launching the simulation with the course loaded, using the course launch argument:

```bash
ros2 launch all_seaing_lab sim.launch.py course:=course_1.yaml
```

The RViz panel that pops up should now include red and green buoys, marking the Follow the Path course. 

Unfinished tasks:
- implement helper function to find midpoint of buoys
- use waypoint follower to navigate the midpoints of buoys
- implement transition logic going from one midpoint to the next