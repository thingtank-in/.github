# thingtank.in

**Robotics for physical AI.**

We believe the next leap in AI happens when models leave the screen and start moving things in the real world.
Our work is to make that cheap, open and repeatable: low-cost robots, controllers you can read in an afternoon,
and training recipes that transfer from simulation to hardware without a research lab behind them.

## What we are building

- **Low-cost robots that learn.** We start with [XLeRobot](https://github.com/Vector-Wangel/XLeRobot), a dual-arm
  mobile manipulator built from SO-101 arms and Feetech STS3215 servos, and push it from scripted demos to learned
  dynamic skills.
- **One runtime, no middleware.** A single Rust process owns the servo buses, cameras, safety limits and policy
  inference. No ROS 2, no message graph, just a loop you can time with a stopwatch.
- **Sim-to-real that holds up.** Policies are trained in MuJoCo with actuator models fit to the real servos, exported
  to ONNX with a contract the runtime checks, and gated on logged sim and robot data before they run on hardware.
- **Everything in the open.** Every crate and package is Apache-2.0, generic where it can be, and documented so the
  next person can rebuild the result.

## Repositories

| Repo | What it is |
|---|---|
| [xlerobot_rust](https://github.com/thingtank-in/xlerobot_rust) | Rust runtime for XLeRobot: servo bus layer on [rustypot](https://github.com/pollen-robotics/rustypot), safety layer, ONNX policy runner, sim gate, coordinator. |
| [xlerobot_rl](https://github.com/thingtank-in/xlerobot_rl) | RL training environments and sim-to-real recipe for XLeRobot: MuJoCo assets, STS3215 actuator model, task registry, ONNX export. |
| [xlerobot_playground](https://github.com/thingtank-in/xlerobot_playground) | Experiments, task packages and hardware add-ons built on xlerobot_rl. First experiment: ping-pong balance, catch, juggle and pass. |
| [xlerobot_web_sim](https://github.com/thingtank-in/xlerobot_web_sim) | XLeRobot in the browser: the ping-pong juggler and its RL policy in MuJoCo WASM. [Open the simulation](https://thingtank-in.github.io/xlerobot_web_sim/). |
| [xlerobot_architecture](https://github.com/thingtank-in/xlerobot_architecture) | How it all fits together: one Rust runtime on the robot, training on a laptop, calibration and teleop as clients. Read this first. |
| [xlerobot_calibrate](https://github.com/thingtank-in/xlerobot_calibrate) | Check, redo by hand, or redo automatically the LeRobot calibration of the SO-101 arms, from the robot computer. Auto calibration follows a plan written by a MuJoCo twin of the robot. |
| [xlerobot_teleops](https://github.com/thingtank-in/xlerobot_teleops) | Drive the robot from a browser: one binary on the robot serves the page and relays to the runtime socket. Three camera feeds, arms, head, base. |

The split follows the one Pollen Robotics use for their robots: runtime, training, playground. Each repo README
links the other two.

## Current focus

Ping-pong with XLeRobot, in stages: measure the servo loop from Rust, port the paddle-balance policy to the Rust
runtime, aim the head camera, then catch, juggle and pass between the two arms. Progress and gates are tracked in
[xlerobot_playground/experiments](https://github.com/thingtank-in/xlerobot_playground/tree/main/experiments).

## Get involved

Issues and pull requests are welcome on any repo. If you have an XLeRobot or SO-101 arm and want to reproduce a
result, open an issue in the matching repo and say which stage you are at.
