# ROS 2 Learning Lab

**ROS 2 Jazzy · Python · rclpy · Custom interfaces**

A hands-on robotics software learning workspace documenting my progress from fundamental ROS 2 nodes to asynchronous communication, custom actions, parameter validation and launch orchestration. It combines runnable experiments with a structured engineering knowledge vault.

This is a learning repository, not a production robotics stack.

## Learning coverage

| Concept | Implementation |
|---|---|
| Nodes and lifecycle basics | `simple_node` |
| Publisher / subscriber | `publisher_node`, `subscriber_node` |
| Services | `add_two_ints_server`, `add_two_ints_client` |
| Custom action with feedback | `fibonacci_action_server`, `fibonacci_action_client` |
| Parameters | `parameter_node` |
| Parameter validation | `parameter_validation_node` |
| Launch orchestration | `multi_nodes.launch.py`, `parameter.launch.py` |

The examples use standard `rclpy.node.Node`; managed lifecycle nodes, action cancellation and production-grade concurrency are not implemented.

## Communication architecture

```mermaid
flowchart LR
    P["Publisher"] -->|"/hello_topic · String"| S["Subscriber"]
    C["Service client"] -->|"/add_two_ints"| R["Service server"]
    R -->|"sum"| C
    AC["Action client"] -->|"/fibonacci · goal"| AS["Action server"]
    AS -->|"feedback / result"| AC
```

| ROS interface | Type |
|---|---|
| `/hello_topic` | `std_msgs/msg/String` |
| `/add_two_ints` | `example_interfaces/srv/AddTwoInts` |
| `/fibonacci` | `my_first_interfaces/action/Fibonacci` |

The Fibonacci action is defined in [Fibonacci.action](src/my_first_interfaces/action/Fibonacci.action).

## Quick start

Prerequisites: Ubuntu 24.04, ROS 2 Jazzy, Python 3.12, colcon and rosdep. Install and initialize rosdep if your ROS installation requires it.

Run from the repository root in Bash:

```bash
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-up-to my_first_pkg --symlink-install
source install/local_setup.bash
```

For Zsh, use the corresponding `.zsh` setup scripts. Source the ROS installation and workspace in every terminal used to run a node.

Both the custom interface package and Python example package are included in the build.

### 1. Topic communication

Start the publisher and subscriber together:

```bash
ros2 launch my_first_pkg multi_nodes.launch.py
```

In another sourced terminal:

```bash
ros2 topic list
ros2 topic info /hello_topic
ros2 topic echo /hello_topic
ros2 topic hz /hello_topic
```

The publisher sends a hello message at a nominal 1 Hz with queue depth 10.

### 2. Service communication

In separate sourced terminals:

```bash
ros2 run my_first_pkg add_two_ints_server
```

```bash
ros2 run my_first_pkg add_two_ints_client
# Alternative CLI request:
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5, b: 7}"
```

The example client requests `5 + 7`. The expected response is `12`.

### 3. Custom action

Run the server and client in separate sourced terminals:

```bash
ros2 run my_first_pkg fibonacci_action_server
```

```bash
ros2 run my_first_pkg fibonacci_action_client
```

The client sends a goal, receives feedback, and receives a Fibonacci sequence result. This educational example has no custom goal-cancellation handling.

### 4. Parameters and validation

```bash
ros2 launch my_first_pkg parameter.launch.py
```

This launch file configures `max_speed` to 0.8 on `/config_node`.

To explore validation separately:

```bash
ros2 run my_first_pkg parameter_validation_node
```

In another sourced terminal:

```bash
ros2 param list /parameter_validation_node
ros2 param set /parameter_validation_node max_speed 3.0
ros2 param set /parameter_validation_node max_speed 6.0
```

The validation callback accepts `max_speed` values between 0.0 and 5.0 and rejects 6.0. It also constrains `robot_mode` to safe, normal or sport; the acceleration descriptor defines a range from 0.0 to 2.0.

## Engineering knowledge vault

The workspace includes 213 Markdown notes in an Obsidian-style vault covering ROS 2 fundamentals, topics and QoS, services, actions, parameters, launch, debugging, CLI usage, exercises and mistakes.

- [ROS 2 Home](learning%20material/ROS2%20VAULT/00%20Home/ROS%202%20Home.md)
- [Study Path](learning%20material/ROS2%20VAULT/00%20Home/Study%20Path.md)
- [CLI Index](learning%20material/ROS2%20VAULT/00%20Home/CLI%20Index.md)

Open the [ROS2 VAULT directory](learning%20material/ROS2%20VAULT) as an Obsidian vault if you want internal note navigation.

## Repository layout

```text
.
├── src/
│   ├── my_first_interfaces/  # Custom Fibonacci action
│   └── my_first_pkg/
│       ├── my_first_pkg/    # Python node examples
│       ├── launch/           # Launch orchestration
│       └── test/             # ROS lint/test scaffolding
├── learning material/
│   ├── ROS2 VAULT/           # Structured learning notes
│   └── notes image/          # Learning visual references
└── README.md
```

Generated `build/`, `install/`, `log/`, Python caches and virtual environments are excluded from version control. Build the workspace locally to recreate them.

## Verification and limitations

```bash
colcon test --packages-select my_first_pkg my_first_interfaces
colcon test-result --verbose
```

The committed tests are lint/copyright/docstring scaffolding; they are not a complete set of behavior or integration tests. The examples use fixed topic/service/action names, simple executors and blocking action feedback delays. These are intentional learning examples, not evidence of hard real-time guarantees. Runtime validation is performed in a ROS 2 environment.

## Author

**Rahul Chaudhari** · B.Tech, Automation and Robotics

A project-wide license has not yet been selected; the package manifests still contain the original placeholder declarations.
