# TurtleBot3 Navigation by Q-Learning, SARSA and DQN

**한국어** · [English](README.md)

> 한양대학교 졸업 프로젝트: Gazebo 시뮬레이션에서 표 기반 **Q-Learning**, **SARSA**, **DQN** 강화학습으로 TurtleBot3 주행을 학습하는 ROS catkin 워크스페이스입니다.

![ROS](https://img.shields.io/badge/ROS-Melodic-22314E)
![Python](https://img.shields.io/badge/Python-2.7%20%7C%203-3776AB)
![Simulator](https://img.shields.io/badge/simulator-Gazebo-FF7F00)

> **저장소 상태.** catkin 워크스페이스(`src/`, `build/`, `devel/`)는 커밋 `12db600`에서 추가되었고 `47ba461`에서 트리에서 제거되었습니다. 현재 트리에는 이 README와 CI 파일만 있습니다. 소스는 git 이력에 남아 있으며 `git show 12db600:<경로>` 또는 `git checkout 12db600 -- src`로 확인할 수 있습니다. 아래 설명은 그 시점의 스냅샷 기준입니다.

## 스냅샷 구성

```mermaid
flowchart LR
  train[openai_examples_projects/<br/>my_turtlebot3_openai_example<br/>qlearn.py · sarsa.py · launch + YAML] --> env[openai_ros<br/>TaskEnv / RobotEnv, Gym 브리지]
  env --> sim[Gazebo + TurtleBot3 패키지]
  dqn[turtlebot3_machine_learning/<br/>turtlebot3_dqn] --> sim
```

```text
src/openai_ros/                    Gazebo <-> OpenAI Gym 브리지 (RobotEnv는 센서·액추에이터, TaskEnv는 보상·종료·행동 공간)
src/openai_examples_projects/      학습 진입점. my_turtlebot3_openai_example이 TurtleBot3 과제
src/turtlebot3*/                   TurtleBot3 패키지, 메시지, 시뮬레이션
src/turtlebot3_machine_learning/   ROBOTIS DQN 패키지(turtlebot3_dqn 단계별 launch 파일)
```

Q-Learning·SARSA 스크립트는 `my_turtlebot3_openai_example/scripts/`(`qlearn.py`, `sarsa.py`, `start_qlearning*.py`, `start_slearning.py`)에 있고 launch 파일은 `start_simulation.launch`, `start_training*.launch`, 하이퍼파라미터는 패키지의 YAML(`config/`)에 있습니다. 워크스페이스에는 파생 원본인 업스트림 예제 과제도 함께 들어 있습니다.

## 빠른 시작(스냅샷 복원 후)

```bash
git checkout 12db600 -- src
catkin_make && source devel/setup.bash
roslaunch my_turtlebot3_openai_example start_training.launch
```

`src/openai_examples_projects/setup_virtualenv_python3.sh`는 Python 3가 필요한 학습 스크립트용 virtualenv를 준비합니다. 스냅샷에는 생성물인 `build/`, `devel/`가 커밋되어 있었으므로 읽지 말고 `catkin_make`로 다시 생성하십시오.

## 요구 환경

ROS Melodic(Python 2.7), Gazebo, TurtleBot3 패키지와 모델.

## 라이선스 및 출처

저장소 최상위에 LICENSE 파일이 없습니다. 스냅샷에는 각자의 라이선스를 가진 서드파티 패키지가 포함됩니다(예: `turtlebot3*` 패키지는 자체 `LICENSE`를 포함하고 `openai_ros`와 ROBOTIS 머신러닝 패키지는 업스트림 프로젝트입니다). 재사용 전에 패키지별로 확인하십시오.
