# Robot-Use Agents (RUA)

[Back to Awesome Dexterous Hands](../README.md)

A robot-use agent can write and run programs that read robot observations and invoke motion or sensing tools. For dexterous hands, the agent can also develop a policy ahead of deployment or use a simulator to generate demonstrations for training.

## Dexterous hands

- ⭐️ **PyRUA-Dex** (November 2026) develops a program for each bimanual task through exploration and refinement. The finished program runs at control time without a language-model call. The authors evaluate it in Bench2Dex and DexJoCo simulation and demonstrate piano playing and brush calligraphy on two physical 22-DoF Sharpa Wave SE hands. [Paper](https://arxiv.org/abs/2611.33144) · [Project and experiments](https://dagroup-pku.github.io/PyRUA-Lean/docs/papers/pyrua-dex/)
- **DexAgent** (September 2026) uses an agent during demonstration generation. From a human video, it reconstructs the scene, generates robot-hand trajectories in simulation, and tests candidate grasps with task-specific checks such as lifting and shaking an object. Policies trained on the generated data were evaluated on eleven real-world tasks. [Paper](https://arxiv.org/abs/2609.35318) · [Project](https://dexagent1.github.io/) · [Code](https://github.com/dexagent1/DexAgent)

## Robot interfaces and evaluation

These references cover robot-arm interfaces and benchmarks useful for designing or evaluating an agent for a multi-finger hand.

- **Fast-RUA** (December 2026) calls 3D perception tools during execution. The authors train for shorter reasoning traces and report subsecond tool calls, simulation results on LIBERO and RoboLab, and long-horizon manipulation on a physical robot. [Paper](https://arxiv.org/abs/2612.06021) · [Code](https://github.com/roboterax/Fast-RUA)
- **OpenRUA** (October 2026) gives a coding agent terminal access to native ROS 2. The agent can inspect sensor data, write a gripper controller, and revise a motion after observing the result on a simulated or physical robot. [Paper](https://arxiv.org/abs/2610.02459) · [Project](https://openrua.sh/) · [Code](https://github.com/terminalworld/OpenRUA)
- **PyRUA-Lean** (October 2026) lets an agent combine robot actions in short Python programs that check observations and retry locally. The paper compares this interface with individual tool calls across 700 simulated task instances using the same planner and robot primitives. [Paper](https://arxiv.org/abs/2610.01939) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean)
- **CaP-X** (March 2026) provides CaP-Gym for executing agent-written perception and control programs, and CaP-Bench for varying the primitives and feedback available to the agent. This lets researchers measure how much task success depends on skills supplied by the interface. The project also provides a real-world Franka Panda setup. [Paper](https://arxiv.org/abs/2603.22435) · [Project](https://capgym.github.io/) · [Code](https://github.com/capgym/cap-x)
