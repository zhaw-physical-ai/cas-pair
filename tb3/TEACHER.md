# TurtleBot3 lab - starting the robots (for teachers)

How to prepare the real robots for Task 3 and hand them out. The robots are set up already:
each has the scripts in `~/tb3-robot` and a user `cas` for the students.

The students start the robot themselves: as `cas`, `./bringup.sh` (Task 3). All you hand out
is a charged robot, its name and the `cas` password. The steps below are for checking a robot
before the lab, or when a group is stuck.

- `<robot>`: the robot's name, written on its sticker. It works as the ssh address.
- Passwords: the `ubuntu` password (yours) and the `cas` password (for the students) - ask the
  lab responsible. They are not written anywhere in this repo.
- Your laptop has to be on the **ZHAW wifi**. From anywhere else the robots are not reachable.

## Start one robot

1. Charged battery in (full = 12.6 V). Switch on at the OpenCR board, wait about a minute for
   the Raspberry Pi.
2. Log in as `ubuntu` and start the robot:
   ```
   ssh ubuntu@<robot>
   cd ~/tb3-robot
   ./bringup.sh
   sleep 15; ./bringup.sh log
   ```

   `bringup.sh` starts the robot's nodes (motors, lidar) and a Zenoh router that only listens on
   the robot itself. The log ends with `Run!`. Keep the robot still for the first 5 s: the gyro
   calibrates. The lidar on top starts spinning.
3. Check it the way a student will see it - a second terminal, as `cas`:
   ```
   ssh cas@<robot>
   ros2 node list          # turtlebot3_node, diff_drive_controller, hlds_laser_publisher, robot_state_publisher
   ros2 topic hz /scan     # about 5 Hz, Ctrl+C to end
   ```
4. Hand it out: robot name and the `cas` password, to a group that has shown you its random walk
   passing Task 2's acceptance tests in the simulation - "Stop" above all. The students follow
   Task 3 in [`TB3-TASK-DESCRIPTION.md`](TB3-TASK-DESCRIPTION.md).

   Stop your check bringup before handing out (`./bringup.sh stop` as `ubuntu`): the group
   starts its own as `cas`. A bringup belongs to the user who started it - only that user can
   stop it, and while it runs a second one says "already running".

`./bringup.sh log` shows the robot's output at any time, without attaching to it.

## After the lab

As whoever started the bringup (normally `cas`), then `ubuntu` for the shutdown:

```
./bringup.sh stop       # stops the motors cleanly, ends the session
sudo shutdown now
```

Wait until the Pi's green LED stops blinking (about 20 s), switch off at the OpenCR, take the
battery out. A battery not used for days goes on the charger's LiPo STORAGE program.

## When something is off

| You see                                                         | Do                                                                                                        |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `ssh: Could not resolve hostname`                             | your laptop is not on the ZHAW wifi                                                                       |
| `cas` sees no nodes                                           | `ros2 daemon stop`, then `ros2 node list` again                                                       |
| `ros2 topic hz /scan` prints nothing, the lidar does not spin | `./bringup.sh stop`, then `./bringup.sh` again. Still not: shut down, switch off and on at the OpenCR |
| `Failed connection with Devices` in the log                   | the motor board hangs: `sudo shutdown now`, switch off and on at the OpenCR, start again                |
| `bringup.sh` says "already running as another user"            | `ubuntu` or `cas` started it: stop it as that user                                                       |
| `bringup.sh` says "already running"                           | `./bringup.sh log` to see it, `./bringup.sh stop` to restart                                          |
| The robot beeps                                                 | low battery: swap it                                                                                      |
| The robot does not move, the node runs                          | another node on `/cmd_vel`? `ros2 topic info /cmd_vel` - teleop left open                             |

Rules for the robots:

- plug or unplug cables only with the robot switched off
- never `apt upgrade` or `do-release-upgrade` on a robot, whatever the login message suggests
- do not change the files in the `ubuntu` home folder, except running the scripts in `~/tb3-robot`
