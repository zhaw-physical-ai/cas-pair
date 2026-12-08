# Hints for the tb3 tasks

For when you are stuck on a TODO in [`../random_walk/`](../random_walk/). Try it yourself first.

## Task 0 - simulator up

- `ros2 topic info /cmd_vel -v` shows the type the robot accepts: `TwistStamped`.
  `ros2 topic info /scan -v` shows a reliable publisher in simulation - the Gazebo bridge's
  default. The real robot's lidar driver publishes best effort.
- Index 0 of `ranges` is straight ahead, and the angles grow counter-clockwise (REP 103: x
  forward, y left, z up). Index 90 is left, index 270 is right. Do not hard-code that: a
  different lidar or driver starts somewhere else and has a different number of rays.

## Task 1 - the package

- `colcon build` does not find `random_walk`: run it in `~/rap/ros2_ws`, not in `src`, and
  check that your clone is below `src`.
- `ros2 run random_walk random_walk` says "No executable found": you did not source
  `install/setup.bash` in this terminal.
- After changing `setup.py`, build again: `--symlink-install` links your Python files, but not
  new entry points or data files.

## Task 2 - random walk

**The robot does not move, and nothing is wrong.** Your publisher sends `Twist`. The robot
ignores it, there is no error - `ros2 topic info /cmd_vel` lists two types on the topic.
Publish `TwistStamped` (TODO 1), and fill in `msg.twist` (TODO 4).

**`AttributeError: ... has no attribute 'pub'`** (or `'sub'`): TODO 1 or 2 is still open, or
the name is not exactly `self.pub` / `self.sub` - the rest of the code uses these names.

**No scan arrives on the real robot, but did in simulation.** A reliable subscription does not
connect to a best-effort publisher, and the real lidar driver is best effort. Use
`qos_profile_sensor_data` (TODO 2): it connects to both.

**It wriggles** (TODO 5). It turns while the obstacle is closer than the threshold, and drives
as soon as it is not - and the next scan puts it back. Two fixes, both needed:
- remember the turn direction once a turn has started, and keep it until the turn ends
- end the turn at a larger distance than it started (hysteresis: start below
  `stop_distance`, end above `clear_distance`)

`python3 -m pytest test/` in the package folder checks exactly this.

**It does not stop on `Ctrl+C`.** TODO 6 sends nothing yet: `node.send(0.0, 0.0)` in `finally`.
It works because `rclpy.init` runs with `SignalHandlerOptions.NO`: rclpy's own handler would
shut ROS down first, and the stop would go nowhere.

**`stop_distance:=0.8` in the launch command changes nothing.** Launch arguments are strings;
the launch file passes them on as typed parameters with `ParameterValue(...)`. Check that you
changed the launch command, not the default in the code, and that you built again.

## Task 3 - the real robot

- `./bringup.sh` says "already running": the robot is up already - `./bringup.sh log` shows
  it. "already running as another user": your teacher started it, ask them to stop it.
- No `Run!` in `./bringup.sh log`, or `Failed connection with Devices`: `./bringup.sh stop`,
  switch the robot off and on at the board, wait a minute, log in again, `./bringup.sh`.
- The lidar does not spin, `ros2 topic hz /scan` prints nothing: the same - stop, switch off
  and on, start again. Still nothing: tell your teacher.
- The robot beeps: low battery. Stop, ask your teacher for a charged one.
- `ros2 node list` empty: an old `ros2` daemon from before. `ros2 daemon stop`, then again.
  `printenv RMW_IMPLEMENTATION` must say `rmw_zenoh_cpp`; if not, log out and in again.
- `ros2 topic hz /scan` works but `node list` is empty: the same old daemon.
- You tried from RunPod: it cannot work. The ZHAW network accepts no connections from
  outside; you log in to the robot from your laptop on the ZHAW wifi.
- The robot does not move: is another node publishing on `/cmd_vel` (`ros2 topic info
  /cmd_vel`)? Teleop left running in another terminal holds it too.
