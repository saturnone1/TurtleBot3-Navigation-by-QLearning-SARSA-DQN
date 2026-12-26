# TurtleBot3 Navigation by Q-Learning, SARSA and DQN

[한국어](README.ko.md) · **English**

> Senior capstone project, Hanyang University: training a TurtleBot3 to navigate with reinforcement learning — tabular **Q-Learning**, **SARSA** and **DQN** — in Gazebo simulation, as a ROS catkin workspace.

![ROS](https://img.shields.io/badge/ROS-Melodic-22314E)
![Python](https://img.shields.io/badge/Python-2.7%20%7C%203-3776AB)
![Simulator](https://img.shields.io/badge/simulator-Gazebo-FF7F00)

> **Repository status.** The catkin workspace (`src/`, `build/`, `devel/`) was committed in `12db600` and removed from the tree by `47ba461`; the current tree holds only this README and CI files. The sources are still in git history — inspect them with `git show 12db600:<path>` or `git checkout 12db600 -- src`. Everything below describes that snapshot.

## Contents of the snapshot

```mermaid
flowchart LR
  train[openai_examples_projects/<br/>my_turtlebot3_openai_example<br/>qlearn.py · sarsa.py · launch + YAML] --> env[openai_ros<br/>TaskEnv / RobotEnv, Gym bridge]
  env --> sim[Gazebo + TurtleBot3 packages]
  dqn[turtlebot3_machine_learning/<br/>turtlebot3_dqn] --> sim
```

```text
src/openai_ros/                    Gazebo <-> OpenAI Gym bridge (RobotEnv owns sensors/actuators, TaskEnv owns reward, termination, actions)
src/openai_examples_projects/      training entry points; my_turtlebot3_openai_example holds the TurtleBot3 task
src/turtlebot3*/                   TurtleBot3 packages, messages and simulations
src/turtlebot3_machine_learning/   ROBOTIS DQN package (turtlebot3_dqn stage launch files)
```

The Q-Learning and SARSA scripts live in `my_turtlebot3_openai_example/scripts/` (`qlearn.py`, `sarsa.py`, `start_qlearning*.py`, `start_slearning.py`) with launch files `start_simulation.launch` and `start_training*.launch`; hyperparameters are in the package's YAML files (`config/`). The workspace also carries the upstream example tasks it was derived from.

## Quick start (after restoring the snapshot)

```bash
git checkout 12db600 -- src
catkin_make && source devel/setup.bash
roslaunch my_turtlebot3_openai_example start_training.launch
```

`src/openai_examples_projects/setup_virtualenv_python3.sh` prepares a Python 3 virtualenv for the training scripts that need it. Generated `build/` and `devel/` were committed in the snapshot; regenerate them with `catkin_make` instead of reading them.

## Requirements

ROS Melodic (Python 2.7), Gazebo, TurtleBot3 packages and models.

## License and provenance

This repository has no top-level LICENSE file. The snapshot bundles third-party packages with their own licenses (e.g. the `turtlebot3*` packages ship their own `LICENSE` files; `openai_ros` and the ROBOTIS machine-learning package are upstream projects) — check each package before reuse.
