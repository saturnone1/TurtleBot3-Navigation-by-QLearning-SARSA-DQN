# TurtleBot3 Navigation by Q-Learning, SARSA and DQN

Senior capstone project, Hanyang University.

A ROS catkin workspace for training a TurtleBot3 to navigate by reinforcement learning,
comparing three approaches — tabular **Q-Learning**, **SARSA**, and **DQN** — in Gazebo
simulation.

## Workspace layout

```text
src/
├─ openai_ros/                  # Gazebo <-> OpenAI Gym bridge: task and robot environments
├─ openai_examples_projects/    # training entry points and launch files per robot/task
│   └─ my_turtlebot3_openai_example/   # the TurtleBot3 navigation task used here
└─ turtlebot3/                  # TurtleBot3 robot packages, messages and course material
    ├─ turtlebot3/
    ├─ turtlebot3_msgs/
    ├─ open_manipulator/
    └─ t3_course/
```

`openai_ros` provides the `RobotEnv` / `TaskEnv` split — the robot environment owns sensor
and actuator plumbing, the task environment owns the reward function, episode termination
and the action space. Training scripts under `openai_examples_projects` consume that as an
ordinary Gym environment, which is what lets the same task be driven by Q-Learning, SARSA
or DQN without touching the simulation side.

The workspace also carries the upstream example tasks it was derived from (CartPole,
Fetch, Husarion, IRI WAM, moving cube, hopper, Parrot drone, Sawyer, Shadow TC, Sumit XL,
WAM-V), which are useful as references for how a task environment is structured.

## Requirements

- ROS Melodic (Python 2.7)
- Gazebo
- TurtleBot3 packages and models

`src/openai_examples_projects/setup_virtualenv_python3.sh` sets up a Python 3 virtualenv
for the training scripts that need it.

## Building

```bash
catkin_make
source devel/setup.bash
```

## Training

Each algorithm has its own launch file under the example package. The general form:

```bash
roslaunch my_turtlebot3_openai_example start_training.launch
```

Hyperparameters (learning rate, discount factor, epsilon schedule, episode and step
limits) are set in the package's YAML config rather than in the scripts.

## Note on tracked files

`build/` and `devel/` are committed in this repository. They are catkin's generated output
and are not sources — regenerate them with `catkin_make` rather than reading them.
