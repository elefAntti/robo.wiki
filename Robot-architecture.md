On the higher level robot architechture should be some kind of state machine or behavior tree([Wikipedia: Behavior trees](https://en.m.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control))) .
Each individual challenge solution or mode such as teleoperation would be a subfsm/subbehavior.

Each state implements:
* enter - called when the state is entered
* update - called repeatedly to do work
* exit - Called on state exit
* (for the behavior tree version) get_state - idle, ready_to_run, running, done

There is a robot class containing the common state and services: sensor readings, motor commands
the top level is sense-plan-act loop. 