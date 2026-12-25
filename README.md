<div align="center">

# Awesome Dexterous Hands

[![GitHub stars](https://img.shields.io/github/stars/CyanHaze/Awesome-Dexterous-Hands?style=social)](https://github.com/CyanHaze/Awesome-Dexterous-Hands/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC--BY--4.0-lightgrey.svg)](./LICENSE)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](./CONTRIBUTING.md)

A curated list of papers, datasets, simulators, hardware platforms, and open-source resources for **dexterous robot hands**.

This repository focuses on concrete hand-object manipulation scenarios: reconstructing human hand-object interaction, retargeting or teleoperating it to robot hands, using tactile sensing for contact-rich execution, and evaluating dexterous manipulation on real tasks.

</div>

<p align="center">
  <img src="assets/cover.png" alt="# Awesome Dexterous Hands" width="100%" style="border-radius: 15px; box-shadow: 0 4px 24px rgba(0,0,0,.1); margin: 5px 0;">
</p>

---

## News & Updates

- [2026.12] Added a [Robot-Use Agents reading list](#robot-use-agents-rua) covering dexterous policy development, demonstration generation, robot interfaces, and evaluation.
- [2026.10] Added sixteen recent resources spanning physics-based retargeting, human-video pipelines, portable demonstration collection, generalist dexterous policies, visual-tactile data, and manipulation benchmarks.
- [2026.09] Added twenty recent resources spanning human-to-robot pipelines, force-aware retargeting, teleoperation, dexterous policy learning, HOI reconstruction, grasp synthesis, hardware, datasets, and benchmarks.
- [2026.08] Expanded the July 2026 collection across retargeting, tactile manipulation, learning, hardware, and benchmarks, added verified official links, and pruned older peripheral entries.
- [2026.06] Repository scaffold launched with the first taxonomy for retargeting, HOI reconstruction, tactile dexterous hands, teleoperation, hardware, datasets, and tasks.
- [Ongoing] Paper and resource contributions are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

---

## Scope

This repo is **robot-hand first**. It is not a general tactile-sensing list, not a general hand-pose list, and not a general robot-manipulation list.

Included:

- Dexterous robot hands, anthropomorphic hands, multi-finger hands, and hand-arm systems.
- Human-to-robot hand retargeting, especially object-aware, contact-preserving, and cross-embodiment methods.
- Dexterous teleoperation and data collection systems.
- HOI reconstruction when it helps recover hand-object pose, contact, motion, or demonstrations for robot hands.
- Tactile sensing when it is attached to robot hands or used for dexterous manipulation.
- Datasets, simulators, benchmarks, and open-source tools for dexterous hand-object manipulation.

Excluded by default:

- Pure human hand pose estimation without object interaction.
- Pure HOI action recognition without 3D geometry, contact, or robot relevance.
- Pure tactile sensor material papers without a robot-hand or manipulation connection.
- General parallel-gripper manipulation, unless it introduces a resource directly useful for dexterous hands.
- General VLA / embodied-AI papers without a dexterous-hand component.

---

## Taxonomy Rationale

The repository is organized around a practical pipeline:

| Stage | Main section | Core question |
|---|---|---|
| Human interaction capture | HOI Reconstruction | What did the human hand and object do? |
| Embodiment transfer and data collection | Retargeting and Teleoperation | How can this interaction become executable on a robot hand? |
| Contact sensing | Tactile Dexterous Hands | What does the robot hand feel during execution? |
| Policy learning and control | Learning and Control for Dexterous Hands | How can dexterous skills become robust policies? |
| Execution | Dexterous Manipulation Tasks | Which task is being solved? |
| Platform | Robot Hands and Hardware | Which hand makes the behavior possible? |
| Evaluation | Datasets, Benchmarks, and Simulators | How do we compare progress? |

The intended center of gravity is **retargeting and dexterous robot-hand execution**. HOI reconstruction and tactile sensing are treated as supporting pillars, not separate unrelated lists.

---

## Categories

<ul style="list-style: none; padding: 0;">
<li style="margin-left: 0;"><a href="#surveys-and-roadmaps">Surveys and Roadmaps</a></li>
<li style="margin-left: 0;"><a href="#robot-use-agents-rua">Robot-Use Agents (RUA)</a></li>
<li style="margin-left: 0;"><a href="#retargeting-and-teleoperation">Retargeting and Teleoperation</a></li>
<li style="margin-left: 0;"><a href="#hoi-reconstruction-for-dexterous-manipulation">HOI Reconstruction for Dexterous Manipulation</a></li>
<li style="margin-left: 0;"><a href="#tactile-dexterous-hands">Tactile Dexterous Hands</a></li>
<li style="margin-left: 0;"><a href="#learning-and-control-for-dexterous-hands">Learning and Control for Dexterous Hands</a></li>
<li style="margin-left: 0;"><a href="#dexterous-manipulation-tasks">Dexterous Manipulation Tasks</a></li>
<li style="margin-left: 0;"><a href="#robot-hands-and-hardware-platforms">Robot Hands and Hardware Platforms</a></li>
<li style="margin-left: 0;"><a href="#datasets-benchmarks-and-simulators">Datasets, Benchmarks, and Simulators</a></li>
<li style="margin-left: 0;"><a href="#open-source-tools-and-tutorials">Open-Source Tools and Tutorials</a></li>
<li style="margin-left: 0;"><a href="#citation">Citation</a></li>
</ul>

> **Legend**<br>
> ⭐️ Must Read / recommended starting point<br>
> ![arXiv](https://img.shields.io/badge/arXiv-Preprint-b31b1b.svg) Preprint<br>
> ![Paper](https://img.shields.io/badge/Paper-Publisher-purple) Published paper<br>
> ![Project](https://img.shields.io/badge/Project-Page-green) Project page<br>
> ![GitHub](https://img.shields.io/badge/GitHub-Code-blue) Official or high-quality implementation<br>
> ![Dataset](https://img.shields.io/badge/Dataset-Download-yellow) Dataset<br>
> ![Benchmark](https://img.shields.io/badge/Benchmark-Evaluation-orange) Benchmark<br>
> **Last Updated:** 2026-12-10

---

# Dexterous Hand Resources

## Surveys and Roadmaps

High-level surveys, primers, and roadmaps for understanding dexterous hands, contact-rich manipulation, tactile sensing, grasping, and adjacent robotics trends.

- **Towards Robotic Dexterous Hand Intelligence: A Survey**. [![arXiv](https://img.shields.io/badge/arXiv-2605.13925-b31b1b.svg)](https://arxiv.org/abs/2605.13925)
- **A Roadmap for AI in Robotics**. [![arXiv](https://img.shields.io/badge/arXiv-2507.19975-b31b1b.svg)](https://arxiv.org/abs/2507.19975) [![Paper](https://img.shields.io/badge/Paper-NMI-purple)](https://doi.org/10.1038/s42256-025-01050-6)
- **A Survey on Imitation Learning for Contact-Rich Tasks in Robotics**. [![arXiv](https://img.shields.io/badge/arXiv-2506.13498-b31b1b.svg)](https://arxiv.org/abs/2506.13498)
- ⭐️ **Dexterous Manipulation through Imitation Learning: A Survey**. [![arXiv](https://img.shields.io/badge/arXiv-2504.03515-b31b1b.svg)](https://arxiv.org/abs/2504.03515)
- **Survey of Learning-based Approaches for Robotic In-Hand Manipulation**. [![arXiv](https://img.shields.io/badge/arXiv-2401.07915-b31b1b.svg)](https://arxiv.org/abs/2401.07915)
- **Deep Learning Approaches to Grasp Synthesis: A Review**. [![arXiv](https://img.shields.io/badge/arXiv-2207.02556-b31b1b.svg)](https://arxiv.org/abs/2207.02556) [![Project](https://img.shields.io/badge/Project-Page-green)](https://rhys-newbury.github.io/projects/6dof/)
- **Tactile Sensing: From Humans to Humanoids**. [![Paper](https://img.shields.io/badge/Paper-TRO-purple)](https://doi.org/10.1109/TRO.2009.2033627)

## Robot-Use Agents (RUA)

A robot-use agent can write and run programs that read robot observations and invoke motion or sensing tools. For dexterous hands, the agent can also develop a policy ahead of deployment or use a simulator to generate demonstrations for training.

### Dexterous Hands

- **WEDex**, "WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?". [![arXiv](https://img.shields.io/badge/arXiv-2612.40532-b31b1b.svg)](https://arxiv.org/abs/2612.40532) [![Project](https://img.shields.io/badge/Project-Page-green)](https://worldengine.ai/wedex/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/worldEngineDev/WEDex-Harness)
- ⭐️ **PyRUA-Dex**, "PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents". [![arXiv](https://img.shields.io/badge/arXiv-2611.33144-b31b1b.svg)](https://arxiv.org/abs/2611.33144) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dagroup-pku.github.io/PyRUA-Lean/docs/papers/pyrua-dex/)
- **DexAgent**, "DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library". [![arXiv](https://img.shields.io/badge/arXiv-2609.35318-b31b1b.svg)](https://arxiv.org/abs/2609.35318) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexagent1.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/dexagent1/DexAgent)

### Robot Interfaces and Evaluation

These references cover robot-arm interfaces and benchmarks useful for designing or evaluating an agent for a multi-finger hand.

- **Fast-RUA**, "Fast-RUA: Post-Training a Real-Time Robot-Use Agent". [![arXiv](https://img.shields.io/badge/arXiv-2612.06021-b31b1b.svg)](https://arxiv.org/abs/2612.06021) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/roboterax/Fast-RUA)
- **OpenRUA**, "OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies". [![arXiv](https://img.shields.io/badge/arXiv-2610.02459-b31b1b.svg)](https://arxiv.org/abs/2610.02459) [![Project](https://img.shields.io/badge/Project-Page-green)](https://openrua.sh/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/terminalworld/OpenRUA)
- **PyRUA-Lean**, "Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens". [![arXiv](https://img.shields.io/badge/arXiv-2610.01939-b31b1b.svg)](https://arxiv.org/abs/2610.01939) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/DAGroup-PKU/PyRUA-Lean)
- **CaP-X**, "CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2603.22435-b31b1b.svg)](https://arxiv.org/abs/2603.22435) [![Project](https://img.shields.io/badge/Project-Page-green)](https://capgym.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/capgym/cap-x)

## Retargeting and Teleoperation

This is the primary category of the repository. It covers methods and systems that map human hand motion, hand-object demonstrations, or interaction intent to executable robot-hand behavior.

### End-to-End Human-to-Robot Pipelines

Systems that connect human videos or demonstrations to robot-executable trajectories, training data, or manipulation policies through multiple stages such as HOI recovery, retargeting, dynamics grounding, and policy learning.

- **Ego2Real**, "Ego2Real: Learning Bimanual Dexterous Manipulation from Egocentric Visuo-Tactile Demonstrations". [![arXiv](https://img.shields.io/badge/arXiv-2611.32101-b31b1b.svg)](https://arxiv.org/abs/2611.32101)
- **OmniHOI**, "OmniHOI: Dexterous Hand-Object Interaction from Monocular Human Video". [![arXiv](https://img.shields.io/badge/arXiv-2610.10855-b31b1b.svg)](https://arxiv.org/abs/2610.10855) [![Project](https://img.shields.io/badge/Project-Page-green)](https://hydrofoooil.github.io/OmniHOI/)
- **DexForge**, "DexForge: High-Fidelity Physics-Informed Dexterous Retargeting". [![arXiv](https://img.shields.io/badge/arXiv-2610.06331-b31b1b.svg)](https://arxiv.org/abs/2610.06331) [![Project](https://img.shields.io/badge/Project-Page-green)](https://wmz1226.github.io/DexForge/) [![GitHub](https://img.shields.io/badge/GitHub-Retargeting_Code-blue)](https://github.com/wmz1226/DexForge)
- **DexAgent**, "DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library". [![arXiv](https://img.shields.io/badge/arXiv-2609.35318-b31b1b.svg)](https://arxiv.org/abs/2609.35318) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexagent1.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/dexagent1/DexAgent)
- **Morphometric Imitation**, "Morphometric Imitation: From Morphology and Contact Aware Hand Retargeting to Sim-to-Real Visuomotor Policy". [![arXiv](https://img.shields.io/badge/arXiv-2609.28660-b31b1b.svg)](https://arxiv.org/abs/2609.28660) [![Project](https://img.shields.io/badge/Project-Page-green)](https://morphometricimitation.github.io/) Code forthcoming.
- **Dex-X**, "Dex-X: Learning Visual-Tactile Dexterous Manipulation From Human Videos with Simulated Interaction". [![arXiv](https://img.shields.io/badge/arXiv-2609.07747-b31b1b.svg)](https://arxiv.org/abs/2609.07747) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexx-code.github.io/dexx-code/) [![GitHub](https://img.shields.io/badge/GitHub-Tutorial_Code-blue)](https://github.com/gcfy63821/dexx_lab)
- **RoboTok**, "RoboTok: An Internet-Scale Data Engine for Human Demonstration Retrieval and Dexterous Manipulation Learning". [![arXiv](https://img.shields.io/badge/arXiv-2609.03199-b31b1b.svg)](https://arxiv.org/abs/2609.03199)
- **LD4WAM**, "LD4WAM: Learning Latent Dynamics from Human Videos for World Action Models". [![arXiv](https://img.shields.io/badge/arXiv-2608.22403-b31b1b.svg)](https://arxiv.org/abs/2608.22403)
- **RoboEdit**, "RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience". [![arXiv](https://img.shields.io/badge/arXiv-2608.18948-b31b1b.svg)](https://arxiv.org/abs/2608.18948) [![Project](https://img.shields.io/badge/Project-Page-green)](https://roboedit.github.io/)
- **AdvDex**, "AdvDex: Learning Dexterous Manipulation from Human Demonstrations via Joint-Aligned Actions and Adversarial Learning". [![arXiv](https://img.shields.io/badge/arXiv-2608.14028-b31b1b.svg)](https://arxiv.org/abs/2608.14028)
- **C2Dex**, "C2Dex: Contact-Consistent Reconstruction and Retargeting for Dexterous Manipulation from Monocular Video". [![arXiv](https://img.shields.io/badge/arXiv-2608.07045-b31b1b.svg)](https://arxiv.org/abs/2608.07045) [![Project](https://img.shields.io/badge/Project-Page-green)](https://k-jie.github.io/C2Dex/)
- **REGRIND**, "A Minimalist Retargeting-Guided Reinforcement Learning Recipe for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.11874-b31b1b.svg)](https://arxiv.org/abs/2607.11874) [![Project](https://img.shields.io/badge/Project-Page-green)](https://www.yunhaifeng.com/REGRIND/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/yunhaif/regrind)
- ⭐️ **CHORD**, "Learning Dexterous Manipulation Using Contact Wrench Guidance From Human Demonstration". [![arXiv](https://img.shields.io/badge/arXiv-2607.00033-b31b1b.svg)](https://arxiv.org/abs/2607.00033) [![Project](https://img.shields.io/badge/Project-Page-green)](https://nvidia-isaac.github.io/video_to_data/chord/)
- **LaST-HD**, "LaST-HD: Learning Latent Physical Reasoning from Scalable Human Data for Robot Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2606.23685-b31b1b.svg)](https://arxiv.org/abs/2606.23685)
- ⭐️ **Do as I Do**, "Do as I Do: Dexterous Manipulation Data from Everyday Human Videos". [![arXiv](https://img.shields.io/badge/arXiv-2606.19333-b31b1b.svg)](https://arxiv.org/abs/2606.19333) [![Project](https://img.shields.io/badge/Project-Page-green)](https://do-as-i-do.com/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/malik-group/do-as-i-do)
- ⭐️ **EgoInfinity**, "EgoInfinity: A Web-Scale 4D Hand-Object Interaction Data Engine for Any-View Robot Retargeting and Video-to-Action Robot Learning". [![arXiv](https://img.shields.io/badge/arXiv-2606.17385-b31b1b.svg)](https://arxiv.org/abs/2606.17385) [![Project](https://img.shields.io/badge/Project-Page-green)](https://rice-robotpi-lab.github.io/EgoInfinity/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Rice-RobotPI-Lab/EgoInfinity) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/Rice-RobotPI-Lab/egoinfinity)
- **V2P-Manip**, "Learning Dexterous Manipulation from Monocular Human Videos". [![arXiv](https://img.shields.io/badge/arXiv-2606.16436-b31b1b.svg)](https://arxiv.org/abs/2606.16436)
- **UniDex**, "A Robot Foundation Suite for Universal Dexterous Hand Control from Egocentric Human Videos". [![arXiv](https://img.shields.io/badge/arXiv-2603.22264-b31b1b.svg)](https://arxiv.org/abs/2603.22264)
- ⭐️ **EgoScale**, "Scaling Dexterous Manipulation with Diverse Egocentric Human Data". [![arXiv](https://img.shields.io/badge/arXiv-2602.16710-b31b1b.svg)](https://arxiv.org/abs/2602.16710)
- ⭐️ **SPIDER**, "SPIDER: Scalable Physics-Informed Dexterous Retargeting". [![arXiv](https://img.shields.io/badge/arXiv-2511.09484-b31b1b.svg)](https://arxiv.org/abs/2511.09484) [![Project](https://img.shields.io/badge/Project-Page-green)](https://jc-bao.github.io/spider-project/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/facebookresearch/spider) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/retarget/retarget_example)
- ⭐️ **DexMachina**, "DexMachina: Functional Retargeting for Bimanual Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2505.24853-b31b1b.svg)](https://arxiv.org/abs/2505.24853) [![Project](https://img.shields.io/badge/Project-Page-green)](https://project-dexmachina.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/MandiZhao/dexmachina)
- ⭐️ **DexWild**, "DexWild: Dexterous Human Interactions for In-the-Wild Robot Policies". [![arXiv](https://img.shields.io/badge/arXiv-2505.07813-b31b1b.svg)](https://arxiv.org/abs/2505.07813) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexwild.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/dexwild/dexwild) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/boardd/dexwild-dataset)
- **Robotic Telekinesis**, "Robotic Telekinesis: Learning a Robotic Hand Imitator by Watching Humans on Youtube". [![arXiv](https://img.shields.io/badge/arXiv-2202.10448-b31b1b.svg)](https://arxiv.org/abs/2202.10448) [![Project](https://img.shields.io/badge/Project-Page-green)](https://robotic-telekinesis.github.io/)
- **DexMV**, "DexMV: Imitation Learning for Dexterous Manipulation from Human Videos". [![arXiv](https://img.shields.io/badge/arXiv-2108.05877-b31b1b.svg)](https://arxiv.org/abs/2108.05877) [![Project](https://img.shields.io/badge/Project-Page-green)](https://yzqin.github.io/dexmv/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/yzqin/dexmv-sim)

### Retargeting Methods

- **ReDexT**, "ReDexT: Learning a Generalizable Residual Policy for Dexterous Retargeting". [![Paper](https://img.shields.io/badge/Paper-PDF-purple)](https://aim-uofa.github.io/ReDexT/assets/paper.pdf) [![Project](https://img.shields.io/badge/Project-Page-green)](https://aim-uofa.github.io/ReDexT/) 2026 preprint; code forthcoming.
- **FlashDexRetarget**, "FlashDexRetarget: Accelerating Dexterous Manipulation Data Generation through Multi-Motion Retargeting". [![arXiv](https://img.shields.io/badge/arXiv-2610.01849-b31b1b.svg)](https://arxiv.org/abs/2610.01849) [![Project](https://img.shields.io/badge/Project-Page-green)](https://holiday-robot.github.io/FlashDexRetarget/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Holiday-Robot/FlashDexRetarget)
- **ReForce**, "ReForce: Learning Force-aware Retargeting for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2608.15560-b31b1b.svg)](https://arxiv.org/abs/2608.15560)
- **AnyDexRT**, "Calibration-Free Dexterous Hand Retargeting with Few-Shot Human Guidance". [![arXiv](https://img.shields.io/badge/arXiv-2607.08341-b31b1b.svg)](https://arxiv.org/abs/2607.08341) [![Project](https://img.shields.io/badge/Project-Page-green)](https://chenxi-wang.github.io/projects/anydexrt)
- **Smooth Operator**, "A Real-Time Sampling-Based Algorithm for Kinematic Hand Retargeting". [![arXiv](https://img.shields.io/badge/arXiv-2607.07491-b31b1b.svg)](https://arxiv.org/abs/2607.07491) [![Project](https://img.shields.io/badge/Project-Page-green)](https://mimicrobotics.github.io/smooth-operator/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/mimicrobotics/mimic_retargeter_lab)
- **ObjRetarget**, "An Object-Aware Motion Retargeting Framework with Anthropomorphic Arm Constraints and Polyhedral Hand Modeling". [![arXiv](https://img.shields.io/badge/arXiv-2607.03828-b31b1b.svg)](https://arxiv.org/abs/2607.03828)
- **TopoRetarget**, "Interaction-Preserving Retargeting for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2606.16272-b31b1b.svg)](https://arxiv.org/abs/2606.16272) [![Project](https://img.shields.io/badge/Project-Page-green)](https://toporetarget2026.github.io/TopoRetarget/)
- **UniDexTok**, "A Unified Dexterous Hand Tokenizer from Real Data". [![arXiv](https://img.shields.io/badge/arXiv-2606.10683-b31b1b.svg)](https://arxiv.org/abs/2606.10683)
- **DexTwist**, "Dexterous Hand Retargeting for Twist Motion via Mixed Reality-based Teleoperation". [![arXiv](https://img.shields.io/badge/arXiv-2605.12182-b31b1b.svg)](https://arxiv.org/abs/2605.12182)
- **TypeTele**, "Releasing Dexterity in Teleoperation by Dexterous Manipulation Types". [![arXiv](https://img.shields.io/badge/arXiv-2507.01857-b31b1b.svg)](https://arxiv.org/abs/2507.01857) [![Project](https://img.shields.io/badge/Project-Page-green)](https://isee-laboratory.github.io/TypeTele/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/iSEE-Laboratory/TypeTele)
- **DexFlow**, "A Unified Approach for Dexterous Hand Pose Retargeting and Interaction". [![arXiv](https://img.shields.io/badge/arXiv-2505.01083-b31b1b.svg)](https://arxiv.org/abs/2505.01083)

### Teleoperation and Data Collection

- **EXOperation**, "EXOperation: Teaching a Dexterous Robot Hand from Within". [![arXiv](https://img.shields.io/badge/arXiv-2612.02910-b31b1b.svg)](https://arxiv.org/abs/2612.02910)
- **DexPort**, "DexPort: A Hand-Held Skill Interface for Dexterous Hand Data Collection". [![arXiv](https://img.shields.io/badge/arXiv-2610.32969-b31b1b.svg)](https://arxiv.org/abs/2610.32969) [![Project](https://img.shields.io/badge/Project-Page-green)](https://amberxie88.github.io/dexport/)
- **Fiber Optic Sensing Glove**, "Fiber Optic Sensing Glove for High Performance Dexterous Manipulation Capture". [![arXiv](https://img.shields.io/badge/arXiv-2608.24572-b31b1b.svg)](https://arxiv.org/abs/2608.24572)
- **ViHaTeleop**, "ViHaTeleop: A Low-Cost, Lightweight Visual-Haptic Teleoperation System for Dexterous Manipulation Learning". [![arXiv](https://img.shields.io/badge/arXiv-2608.16572-b31b1b.svg)](https://arxiv.org/abs/2608.16572)
- **NestDex**, "NestDex: Nested Policy Learning with Copilot Assisted Teleoperation for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2608.13362-b31b1b.svg)](https://arxiv.org/abs/2608.13362) [![Project](https://img.shields.io/badge/Project-Page-green)](https://aus.bot/research/nestdex)
- **DexDirect**, "Direct Kinesthetic Arm Guidance for Efficient Dexterous Demonstration Collection". [![arXiv](https://img.shields.io/badge/arXiv-2607.27784-b31b1b.svg)](https://arxiv.org/abs/2607.27784)
- **TeleDexter**, "Towards Human-level Dexterous Teleoperation". [![arXiv](https://img.shields.io/badge/arXiv-2607.11481-b31b1b.svg)](https://arxiv.org/abs/2607.11481) [![Project](https://img.shields.io/badge/Project-Page-green)](https://bigai-dex.github.io/blog/teledexter/)
- **DexTele**, "A Dual-Arm Dexterous Teleoperation System Based on Motion Retargeting and Adaptive Force Control". [![arXiv](https://img.shields.io/badge/arXiv-2607.05883-b31b1b.svg)](https://arxiv.org/abs/2607.05883) [![Project](https://img.shields.io/badge/Project-Page-green)](https://3469627147abc.github.io/DexTele/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ZaynLeung/Robotelop)
- **ART-Glove**, "ART-Glove: Articulated Tactile Glove for Contact-Grounded Dexterous Interaction Capture". [![arXiv](https://img.shields.io/badge/arXiv-2606.16370-b31b1b.svg)](https://arxiv.org/abs/2606.16370)
- **AetheRock**, "An Arm-Worn Robot Teaching System for Force-Guided Vision-Tactile Learning". [![arXiv](https://img.shields.io/badge/arXiv-2606.09777-b31b1b.svg)](https://arxiv.org/abs/2606.09777)
- **RealDexUMI**, "A Wearable Universal Manipulation Interface for Dexterous Robot Learning". [![arXiv](https://img.shields.io/badge/arXiv-2606.06033-b31b1b.svg)](https://arxiv.org/abs/2606.06033) [![Project](https://img.shields.io/badge/Project-Page-green)](https://research.beingbeyond.com/realdexumi)
- **DEX-Mouse**, "DEX-Mouse: A Low-cost Portable and Universal Interface with Force Feedback for Data Collection of Dexterous Robotic Hands". [![arXiv](https://img.shields.io/badge/arXiv-2604.15013-b31b1b.svg)](https://arxiv.org/abs/2604.15013) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-mouse.github.io/)
- **UniDex-Cap**, from "UniDex: A Robot Foundation Suite for Universal Dexterous Hand Control from Egocentric Human Videos". [![arXiv](https://img.shields.io/badge/arXiv-2603.22264-b31b1b.svg)](https://arxiv.org/abs/2603.22264)
- **DEXOP**, "DEXOP: A Device for Robotic Transfer of Dexterous Human Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2509.04441-b31b1b.svg)](https://arxiv.org/abs/2509.04441) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-op.github.io/)
- **ByteDexter Teleoperation**, "Dexterous Teleoperation of 20-DoF ByteDexter Hand via Human Motion Retargeting". [![arXiv](https://img.shields.io/badge/arXiv-2507.03227-b31b1b.svg)](https://arxiv.org/abs/2507.03227) [![Project](https://img.shields.io/badge/Project-Page-green)](https://byte-dexter.github.io/)
- **DexUMI**, "DexUMI: Using Human Hand as the Universal Manipulation Interface for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2505.21864-b31b1b.svg)](https://arxiv.org/abs/2505.21864)
- ⭐️ **DexCap**, "DexCap: Scalable and Portable Mocap Data Collection System for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2403.07788-b31b1b.svg)](https://arxiv.org/abs/2403.07788) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-cap.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/j96w/DexCap) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/chenwangj/DexCap-Data)
- **DexPilot**, "DexPilot: Vision Based Teleoperation of Dexterous Robotic Hand-Arm System". [![arXiv](https://img.shields.io/badge/arXiv-1910.03135-b31b1b.svg)](https://arxiv.org/abs/1910.03135) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/dex-pilot)

## HOI Reconstruction for Dexterous Manipulation

This section covers HOI reconstruction and upstream egocentric hand-motion recovery when they provide hand-object geometry, contact, dynamics, or demonstrations that can support dexterous manipulation.

### Reconstruction and Tracking

- **GraspHOI**, "GraspHOI: Full-Body 3D Human-Object Reconstruction with Finger-Level Grasps from a Single In-the-Wild Image". [![arXiv](https://img.shields.io/badge/arXiv-2608.28386-b31b1b.svg)](https://arxiv.org/abs/2608.28386)
- ⭐️ **EmbodMoCap**, "Embodied Motion Capture: 4D Human Reconstruction in Everyday Environments". [![arXiv](https://img.shields.io/badge/arXiv-2602.23205-b31b1b.svg)](https://arxiv.org/abs/2602.23205) [![Project](https://img.shields.io/badge/Project-Page-green)](https://wenjiawang0312.github.io/projects/embodmocap/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/WenjiaWang0312/EmbodMocap)
- **WHOLE**, "World-Grounded Hand-Object Lifted from Egocentric Videos". [![arXiv](https://img.shields.io/badge/arXiv-2602.22209-b31b1b.svg)](https://arxiv.org/abs/2602.22209) [![Project](https://img.shields.io/badge/Project-Page-green)](https://judyye.github.io/whole-www/)
- **ForeHOI**, "ForeHOI: Feed-forward 3D Object Reconstruction from Daily Hand-Object Interaction Videos". [![arXiv](https://img.shields.io/badge/arXiv-2602.06226-b31b1b.svg)](https://arxiv.org/abs/2602.06226) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Tao-11-chen/ForeHOI)
- **AGILE**, "Hand-Object Interaction Reconstruction from Video via Agentic Generation". [![arXiv](https://img.shields.io/badge/arXiv-2602.04672-b31b1b.svg)](https://arxiv.org/abs/2602.04672) [![Project](https://img.shields.io/badge/Project-Page-green)](https://agile-hoi.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/aim-uofa/AGILE)
- **EgoGrasp**, "World-Space Hand-Object Interaction Reconstruction from Egocentric Videos". [![arXiv](https://img.shields.io/badge/arXiv-2601.01050-b31b1b.svg)](https://arxiv.org/abs/2601.01050) [![Project](https://img.shields.io/badge/Project-Page-green)](https://frank-f2022.github.io/projects/EgoGrasp/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/MINT-SJTU/EgoGrasp)
- **Follow My Hold**, "Hand-Object Interaction Reconstruction through Geometric Guidance". [![arXiv](https://img.shields.io/badge/arXiv-2508.18213-b31b1b.svg)](https://arxiv.org/abs/2508.18213) [![Project](https://img.shields.io/badge/Project-Page-green)](https://aidilayce.github.io/FollowMyHold-page/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/aidilayce/FollowMyHold)
- **HaWoR**, "High-fidelity Hand Motion Reconstruction in World Coordinates from Egocentric Videos". [![arXiv](https://img.shields.io/badge/arXiv-2501.02973-b31b1b.svg)](https://arxiv.org/abs/2501.02973) [![Project](https://img.shields.io/badge/Project-Page-green)](https://hawor-project.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ThunderVVV/HaWoR)
- ⭐️ **Dyn-HaMR**, "Recovering 4D Interacting Hand Motion from a Dynamic Camera". [![arXiv](https://img.shields.io/badge/arXiv-2412.12861-b31b1b.svg)](https://arxiv.org/abs/2412.12861) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dyn-hamr.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ZhengdiYu/Dyn-HaMR)
- **ViTaM-D**, "Dynamic Reconstruction of Hand-Object Interaction with Distributed Force-aware Contact Representation". [![arXiv](https://img.shields.io/badge/arXiv-2411.09572-b31b1b.svg)](https://arxiv.org/abs/2411.09572) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/vitam-d/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/jeffsonyu/ViTaM-D)
- ⭐️ **WiLoR**, "End-to-End 3D Hand Localization and Reconstruction in-the-wild". [![arXiv](https://img.shields.io/badge/arXiv-2409.12259-b31b1b.svg)](https://arxiv.org/abs/2409.12259) [![Project](https://img.shields.io/badge/Project-Page-green)](https://rolpotamias.github.io/WiLoR/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/rolpotamias/WiLoR)
- **G-HOP**, "Generative Hand-Object Prior for Interaction Reconstruction and Grasp Synthesis". [![arXiv](https://img.shields.io/badge/arXiv-2404.12383-b31b1b.svg)](https://arxiv.org/abs/2404.12383) [![Project](https://img.shields.io/badge/Project-Page-green)](https://judyye.github.io/ghop-www)
- ⭐️ **HOLD**, "Category-agnostic 3D Reconstruction of Interacting Hands and Objects from Video". [![arXiv](https://img.shields.io/badge/arXiv-2311.18448-b31b1b.svg)](https://arxiv.org/abs/2311.18448) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/zc-alexfan/hold)

## Tactile Dexterous Hands

Tactile papers are included when the sensor, representation, or policy is connected to robot hands, manipulation, contact estimation, or data collection.

### Tactile Sensing and Perception

- **TacWAM**, "Anchor-Guided World Action Model with Mechanics-Aware Tactile Prediction". [![arXiv](https://img.shields.io/badge/arXiv-2607.28391-b31b1b.svg)](https://arxiv.org/abs/2607.28391)
- **TouchWorld**, "A Predictive and Reactive Tactile Foundation Model for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.07287-b31b1b.svg)](https://arxiv.org/abs/2607.07287) [![Project](https://img.shields.io/badge/Project-Page-green)](https://phanes-lab.github.io/TouchWorld-website/)
- **Current as Touch**, "Proprioceptive Contact Feedback for Compliant Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.03529-b31b1b.svg)](https://arxiv.org/abs/2607.03529) [![Project](https://img.shields.io/badge/Project-Page-green)](https://cat.chenyangma.com/)
- **H-Tac**, "Human-Centric Transferable Tactile Pre-Training for Dexterous Robotic Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.01067-b31b1b.svg)](https://arxiv.org/abs/2607.01067) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/BeingBeyond/TTP) [![Dataset](https://img.shields.io/badge/Dataset-Sample-yellow)](https://huggingface.co/datasets/BeingBeyond/H-Tac_Sample)
- ⭐️ **Tactile Genesis**, "Tactile Genesis: Exploring Tactile Sensors at Scale for Learning Dexterous Tasks". [![arXiv](https://img.shields.io/badge/arXiv-2606.22332-b31b1b.svg)](https://arxiv.org/abs/2606.22332) [![Project](https://img.shields.io/badge/Project-Page-green)](https://neuroagents-lab.github.io/2026-tactile-genesis/)
- **HT-Bench**, "HT-Bench: Benchmarking and Learning Dexterous Full-Hand Tactile Representations with Egocentric Vision". [![arXiv](https://img.shields.io/badge/arXiv-2606.19161-b31b1b.svg)](https://arxiv.org/abs/2606.19161)
- **FingerEye**, "FingerEye: In-Hand Vision-Tactile Sensor for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2604.20689-b31b1b.svg)](https://arxiv.org/abs/2604.20689) [![Project](https://img.shields.io/badge/Project-Page-green)](https://nus-lins-lab.github.io/FingerEyeWeb/)
- **Sparsh / TacBench**, "Sparsh: Self-supervised Touch Representations for Vision-based Tactile Sensing". [![arXiv](https://img.shields.io/badge/arXiv-2410.24090-b31b1b.svg)](https://arxiv.org/abs/2410.24090) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sparsh-ssl.github.io/)
- **AnySkin**, "Plug-and-play Skin Sensing for Robotic Touch". [![arXiv](https://img.shields.io/badge/arXiv-2409.08276-b31b1b.svg)](https://arxiv.org/abs/2409.08276) [![Project](https://img.shields.io/badge/Project-Page-green)](https://any-skin.github.io/)

### Tactile In-Hand Manipulation

- **Closing the Reality Gap**, "Zero-Shot Sim-to-Real Deployment for Dexterous Force-Based Grasping and Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.04940-b31b1b.svg)](https://arxiv.org/abs/2607.04940)
- **TacGNN**, "TacGNN: Learning Tactile-based In-hand Manipulation with a Blind Robot". [![arXiv](https://img.shields.io/badge/arXiv-2304.00736-b31b1b.svg)](https://arxiv.org/abs/2304.00736)
- ⭐️ **Dexterity from Touch / T-Dex**, "Dexterity from Touch: Self-Supervised Pre-Training of Tactile Representations with Robotic Play". [![arXiv](https://img.shields.io/badge/arXiv-2303.12076-b31b1b.svg)](https://arxiv.org/abs/2303.12076) [![Project](https://img.shields.io/badge/Project-Page-green)](https://tactile-dexterity.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/irmakguzey/tactile-dexterity)
- ⭐️ **Touch Dexterity**, "Rotating without Seeing: Towards In-hand Dexterity through Touch". [![arXiv](https://img.shields.io/badge/arXiv-2303.10880-b31b1b.svg)](https://arxiv.org/abs/2303.10880) [![Project](https://img.shields.io/badge/Project-Page-green)](https://touchdexterity.github.io)
- **Learning Purely Tactile In-Hand Manipulation with a Torque-Controlled Hand**. [![arXiv](https://img.shields.io/badge/arXiv-2204.03698-b31b1b.svg)](https://arxiv.org/abs/2204.03698)

### Visuo-Tactile Dexterous Manipulation

- **VTAP Gripper**, "Synergizing Fingertip Sensing and a Visuo-Tactile Active Palm for Dexterous In-Hand Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.15448-b31b1b.svg)](https://arxiv.org/abs/2607.15448) [![Project](https://img.shields.io/badge/Project-Page-green)](https://yuhao-zhou.com/vtap/index.html)
- **CoorGrasp**, "Coordinated Contact Control for Adaptive Dexterous Grasping Under Uncertainty". [![arXiv](https://img.shields.io/badge/arXiv-2607.03557-b31b1b.svg)](https://arxiv.org/abs/2607.03557) [![Project](https://img.shields.io/badge/Project-Page-green)](https://ada-grasp-ctrl.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ada-grasp-ctrl/ada-grasp-ctrl)
- ⭐️ **T-Rex**, "T-Rex: Tactile-Reactive Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2606.17055-b31b1b.svg)](https://arxiv.org/abs/2606.17055) [![Project](https://img.shields.io/badge/Project-Page-green)](https://tactile-rex.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ZhuoyangLiu2005/T-Rex) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/zekaiwang/trex_dataset)
- **RAPID Hand**, "A Robust, Affordable, Perception-Integrated, Dexterous Manipulation Platform for Generalist Robot Autonomy". [![arXiv](https://img.shields.io/badge/arXiv-2506.07490-b31b1b.svg)](https://arxiv.org/abs/2506.07490)
- **TacSL**, "A Library for Visuotactile Sensor Simulation and Learning". [![arXiv](https://img.shields.io/badge/arXiv-2408.06506-b31b1b.svg)](https://arxiv.org/abs/2408.06506) [![Project](https://img.shields.io/badge/Project-Page-green)](https://iakinola23.github.io/tacsl/)
- **Robot Synesthesia**, "Robot Synesthesia: In-Hand Manipulation with Visuotactile Sensing". [![arXiv](https://img.shields.io/badge/arXiv-2312.01853-b31b1b.svg)](https://arxiv.org/abs/2312.01853) [![Project](https://img.shields.io/badge/Project-Page-green)](https://yingyuan0414.github.io/visuotactile/)

## Learning and Control for Dexterous Hands

Representative reinforcement learning, imitation learning, model-based control, perception-based control, and sim-to-real systems for dexterous robot hands.

- **DexMimicAnything**, "DexMimicAnything: Learning Generalizable In-Hand Manipulation Skills from Human Demonstrations". [![arXiv](https://img.shields.io/badge/arXiv-2611.39288-b31b1b.svg)](https://arxiv.org/abs/2611.39288) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexmimicanything.github.io/)
- **DONIC**, "DONIC: Generalist Dexterous Bimanual Tracking Control from Human Demonstrations". [![arXiv](https://img.shields.io/badge/arXiv-2610.29997-b31b1b.svg)](https://arxiv.org/abs/2610.29997) [![Project](https://img.shields.io/badge/Project-Page-green)](https://ropedia.github.io/DONIC/) [![GitHub](https://img.shields.io/badge/GitHub-BiHOI_Pipeline-blue)](https://github.com/Ropedia/DONIC) Policy code, checkpoints, and BiHOI dataset forthcoming.
- **AdaDex**, "Learning Adaptable Dexterous Skills via Hybrid Dexterous Mimicking". [![arXiv](https://img.shields.io/badge/arXiv-2610.28628-b31b1b.svg)](https://arxiv.org/abs/2610.28628) [![Project](https://img.shields.io/badge/Project-Page-green)](https://yuxuank.com/AdaDex/) Code forthcoming.
- **DexMimic**, "DexMimic: A Generalist Dexterous Hand-Object Tracking Policy via Value-Guided Reset Allocation". [![arXiv](https://img.shields.io/badge/arXiv-2610.19089-b31b1b.svg)](https://arxiv.org/abs/2610.19089) [![Project](https://img.shields.io/badge/Project-Page-green)](https://zhexiluo.github.io/DexMimic/)
- **DexFLEX**, "DexFLEX: Contact-Aware Foundation Controller for Command-Guided Dexterity". [![arXiv](https://img.shields.io/badge/arXiv-2610.14372-b31b1b.svg)](https://arxiv.org/abs/2610.14372) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-flex.github.io/)
- **EigenDEXplore**, "EigenDEXplore: Structured Exploration for Dexterous Manipulation with Human Priors". [![arXiv](https://img.shields.io/badge/arXiv-2610.07681-b31b1b.svg)](https://arxiv.org/abs/2610.07681) [![Project](https://img.shields.io/badge/Project-Page-green)](https://eigendexplore.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/hgupt3/eigendexplore)
- **GALATEA**, "Grounding Generated Video Plans in Simulation Towards Versatile Dexterous Controllers". [![arXiv](https://img.shields.io/badge/arXiv-2609.10050-b31b1b.svg)](https://arxiv.org/abs/2609.10050) [![Project](https://img.shields.io/badge/Project-Page-green)](https://boyuan-an.github.io/GALATEA/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/boyuan-an/GALATEA)
- **DemoMimic**, "One Demonstration, Many Objects: Generalizing Manipulation via Local Contact Geometry". [![arXiv](https://img.shields.io/badge/arXiv-2609.01938-b31b1b.svg)](https://arxiv.org/abs/2609.01938)
- ⭐️ **Motus2**, "Motus2: A Self-Evolving General World Model for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2608.30237-b31b1b.svg)](https://arxiv.org/abs/2608.30237)
- **SPD**, "Pre-training Visual Dexterity in Simulation". [![arXiv](https://img.shields.io/badge/arXiv-2608.15917-b31b1b.svg)](https://arxiv.org/abs/2608.15917) [![Project](https://img.shields.io/badge/Project-Page-green)](https://spd.bot/)
- **AdaDexGrasp**, "AdaDexGrasp: Adaptive Dexterous Grasping via 3D Visuo-Tactile Representation Fusion". [![arXiv](https://img.shields.io/badge/arXiv-2608.07600-b31b1b.svg)](https://arxiv.org/abs/2608.07600)
- **UniCross**, "Unified Cross-Skill Dexterous Manipulation Synthesis". [![arXiv](https://img.shields.io/badge/arXiv-2607.28198-b31b1b.svg)](https://arxiv.org/abs/2607.28198)
- **LAMP**, "Latent Motion Prior-Guided Real-World Learning for Dexterous Hand Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.06323-b31b1b.svg)](https://arxiv.org/abs/2607.06323)
- **Mask2Real-WM**, "Segmentation Masks as a Sim-to-Real Bridge for Controllable Dexterous World Models". [![arXiv](https://img.shields.io/badge/arXiv-2607.04546-b31b1b.svg)](https://arxiv.org/abs/2607.04546) [![Project](https://img.shields.io/badge/Project-Page-green)](https://srl-ethz.github.io/Mask2Real-WM/)
- **UHAS**, "Cross-Embodiment Robot Manipulation via a Unified Hand Action Space". [![arXiv](https://img.shields.io/badge/arXiv-2607.03570-b31b1b.svg)](https://arxiv.org/abs/2607.03570) [![Project](https://img.shields.io/badge/Project-Page-green)](https://irvlutd.github.io/UHAS/)
- **TSIGL**, "Learning Stable In-Grasp Manipulation in a Non-Dropping Action Space". [![arXiv](https://img.shields.io/badge/arXiv-2606.28196-b31b1b.svg)](https://arxiv.org/abs/2606.28196)
- **Mana**, "Dexterous Manipulation of Articulated Tools". [![arXiv](https://img.shields.io/badge/arXiv-2606.13677-b31b1b.svg)](https://arxiv.org/abs/2606.13677)
- ⭐️ **ManipTrans**, "Efficient Dexterous Bimanual Manipulation Transfer via Residual Learning". [![arXiv](https://img.shields.io/badge/arXiv-2503.21860-b31b1b.svg)](https://arxiv.org/abs/2503.21860) [![Project](https://img.shields.io/badge/Project-Page-green)](https://maniptrans.github.io) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ManipTrans/ManipTrans)
- **DexTrack**, "DexTrack: Towards Generalizable Neural Tracking Control for Dexterous Manipulation from Human References". [![arXiv](https://img.shields.io/badge/arXiv-2502.09614-b31b1b.svg)](https://arxiv.org/abs/2502.09614) [![Project](https://img.shields.io/badge/Project-Page-green)](https://meowuu7.github.io/DexTrack/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Meowuu7/DexTrack)
- **DexHandDiff**, "DexHandDiff: Interaction-aware Diffusion Planning for Adaptive Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2411.18562-b31b1b.svg)](https://arxiv.org/abs/2411.18562) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexdiffuser.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Liang-ZX/DexHandDiff)
- **ObjDex**, "Object-Centric Dexterous Manipulation from Human Motion Data". [![arXiv](https://img.shields.io/badge/arXiv-2411.04005-b31b1b.svg)](https://arxiv.org/abs/2411.04005) [![Project](https://img.shields.io/badge/Project-Page-green)](https://cypypccpy.github.io/obj-dex.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/cypypccpy/ObjDexEnvs)
- **DextrAH-G**, "DextrAH-G: Pixels-to-Action Dexterous Arm-Hand Grasping with Geometric Fabrics". [![arXiv](https://img.shields.io/badge/arXiv-2407.02274-b31b1b.svg)](https://arxiv.org/abs/2407.02274) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/dextrah-g) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/NVlabs/DEXTRAH)
- **DexPoint**, "DexPoint: Generalizable Point Cloud Reinforcement Learning for Sim-to-Real Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2211.09423-b31b1b.svg)](https://arxiv.org/abs/2211.09423) [![Project](https://img.shields.io/badge/Project-Page-green)](https://yzqin.github.io/dexpoint/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/yzqin/dexpoint-release)
- **DeXtreme**, "Transfer of Agile In-Hand Manipulation from Simulation to Reality". [![arXiv](https://img.shields.io/badge/arXiv-2210.13702-b31b1b.svg)](https://arxiv.org/abs/2210.13702) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dextreme.org/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/isaac-sim/IsaacGymEnvs/tree/main/isaacgymenvs/tasks/dextreme)
- **HORA**, "In-Hand Object Rotation via Rapid Motor Adaptation". [![arXiv](https://img.shields.io/badge/arXiv-2210.04887-b31b1b.svg)](https://arxiv.org/abs/2210.04887) [![Project](https://img.shields.io/badge/Project-Page-green)](https://haozhi.io/hora/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/HaozhiQi/hora)
- **General In-Hand Re-Orientation**, "A System for General In-Hand Object Re-Orientation". [![arXiv](https://img.shields.io/badge/arXiv-2111.03043-b31b1b.svg)](https://arxiv.org/abs/2111.03043) [![Project](https://img.shields.io/badge/Project-Page-green)](https://taochenshh.github.io/projects/in-hand-reorientation) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Improbable-AI/dexenv)
- ⭐️ **OpenAI Dactyl**, "Solving Rubik's Cube with a Robot Hand". [![arXiv](https://img.shields.io/badge/arXiv-1910.07113-b31b1b.svg)](https://arxiv.org/abs/1910.07113) [![Project](https://img.shields.io/badge/Project-Page-green)](https://openai.com/index/solving-rubiks-cube/)
- **PDDM**, "Deep Dynamics Models for Learning Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-1909.11652-b31b1b.svg)](https://arxiv.org/abs/1909.11652) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/pddm/)
- ⭐️ **DAPG**, "Learning Complex Dexterous Manipulation with Deep Reinforcement Learning and Demonstrations". [![arXiv](https://img.shields.io/badge/arXiv-1709.10087-b31b1b.svg)](https://arxiv.org/abs/1709.10087) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/deeprl-dexterous-manipulation) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/aravindr93/hand_dapg)

## Dexterous Manipulation Tasks

Task-oriented papers and benchmarks can be listed here as a scene index even if their primary entries appear in retargeting, learning and control, tactile, teleoperation, datasets, or benchmarks.

- **CoToGrasp**, "CoToGrasp: Contact-Topology-Conditioned Dexterous Grasp Synthesis via Canonical Workspace Learning". [![arXiv](https://img.shields.io/badge/arXiv-2608.19776-b31b1b.svg)](https://arxiv.org/abs/2608.19776) [![Project](https://img.shields.io/badge/Project-Page-green)](https://cea-list.github.io/cotograspweb/)
- **BiCompoDiff**, "Grasp, Handover, Rotate: Bimanual Object Reorientation via Compositional Diffusion and Energy-Based Optimization". [![arXiv](https://img.shields.io/badge/arXiv-2607.21341-b31b1b.svg)](https://arxiv.org/abs/2607.21341)
- **GraspGraphNet**, "Graph-Structured Multi-Embodiment Dexterous Grasp Generation". [![arXiv](https://img.shields.io/badge/arXiv-2607.11031-b31b1b.svg)](https://arxiv.org/abs/2607.11031) [![Project](https://img.shields.io/badge/Project-Page-green)](https://lysees.github.io/graspgraphnet-page/)
- **HUGS**, "Guiding Unified Dexterous Grasp Synthesis Across Modes and Scales via Learned Human Priors". [![arXiv](https://img.shields.io/badge/arXiv-2607.04554-b31b1b.svg)](https://arxiv.org/abs/2607.04554) [![Project](https://img.shields.io/badge/Project-Page-green)](https://hugs-dex.github.io/)
- **DexJoCo**, "DexJoCo: A Benchmark and Toolkit for Task-Oriented Dexterous Manipulation on MuJoCo". [![arXiv](https://img.shields.io/badge/arXiv-2605.16257-b31b1b.svg)](https://arxiv.org/abs/2605.16257) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexjoco.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/brave-eai/dexjoco) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/DexJoCo/DexJoCo-Datasets-LeRobot)
- **ViserDex**, "ViserDex: Visual Sim-to-Real for Robust Dexterous In-hand Reorientation". [![arXiv](https://img.shields.io/badge/arXiv-2604.11138-b31b1b.svg)](https://arxiv.org/abs/2604.11138) [![Project](https://img.shields.io/badge/Project-Page-green)](https://rffr.leggedrobotics.com/works/viserdex/)
- **SimToolReal**, "SimToolReal: An Object-Centric Policy for Zero-Shot Dexterous Tool Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2602.16863-b31b1b.svg)](https://arxiv.org/abs/2602.16863) [![Project](https://img.shields.io/badge/Project-Page-green)](https://simtoolreal.github.io/index.html) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/tylerlum/simtoolreal)
- **DexH2R**, "DexH2R: A Benchmark for Dynamic Dexterous Grasping in Human-to-Robot Handover". [![arXiv](https://img.shields.io/badge/arXiv-2506.23152-b31b1b.svg)](https://arxiv.org/abs/2506.23152) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexh2r.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/4DVLab/DexH2R)
- **Visuomotor Diffusion for In-Hand Manipulation**, "Learning Dexterous In-Hand Manipulation with Multifingered Hands via Visuomotor Diffusion". [![arXiv](https://img.shields.io/badge/arXiv-2503.02587-b31b1b.svg)](https://arxiv.org/abs/2503.02587) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-manip.github.io/)
- **FunGrasp**, "FunGrasp: Functional Grasping for Diverse Dexterous Hands". [![arXiv](https://img.shields.io/badge/arXiv-2411.16755-b31b1b.svg)](https://arxiv.org/abs/2411.16755) [![Project](https://img.shields.io/badge/Project-Page-green)](https://hly-123.github.io/FunGrasp/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Hly-123/Fungrasp_code)
- **ObjDex**, "Object-Centric Dexterous Manipulation from Human Motion Data". [![arXiv](https://img.shields.io/badge/arXiv-2411.04005-b31b1b.svg)](https://arxiv.org/abs/2411.04005) [![Project](https://img.shields.io/badge/Project-Page-green)](https://cypypccpy.github.io/obj-dex.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/cypypccpy/ObjDexEnvs)
- ⭐️ **DexMimicGen**, "DexMimicGen: Automated Data Generation for Bimanual Dexterous Manipulation via Imitation Learning". [![arXiv](https://img.shields.io/badge/arXiv-2410.24185-b31b1b.svg)](https://arxiv.org/abs/2410.24185) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexmimicgen.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/NVlabs/dexmimicgen) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/MimicGen/dexmimicgen_datasets)
- **DextrAH-G**, "DextrAH-G: Pixels-to-Action Dexterous Arm-Hand Grasping with Geometric Fabrics". [![arXiv](https://img.shields.io/badge/arXiv-2407.02274-b31b1b.svg)](https://arxiv.org/abs/2407.02274) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/dextrah-g) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/NVlabs/DEXTRAH)
- **DexDiffuser**, "DexDiffuser: Generating Dexterous Grasps with Diffusion Models". [![arXiv](https://img.shields.io/badge/arXiv-2402.02989-b31b1b.svg)](https://arxiv.org/abs/2402.02989) [![Project](https://img.shields.io/badge/Project-Page-green)](https://yulihn.github.io/DexDiffuser_page/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/YuLiHN/DexDiffuser)
- **MultiGrasp**, "Grasp Multiple Objects with One Hand". [![arXiv](https://img.shields.io/badge/arXiv-2310.15599-b31b1b.svg)](https://arxiv.org/abs/2310.15599) [![Project](https://img.shields.io/badge/Project-Page-green)](https://multigrasp.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/MultiGrasp/MultiGrasp)
- **DexArt**, "DexArt: Benchmarking Generalizable Dexterous Manipulation with Articulated Objects". [![arXiv](https://img.shields.io/badge/arXiv-2305.05706-b31b1b.svg)](https://arxiv.org/abs/2305.05706) [![Project](https://img.shields.io/badge/Project-Page-green)](https://www.chenbao.tech/dexart/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Kami-code/dexart-release)
- **UniDexGrasp++**, "UniDexGrasp++: Improving Dexterous Grasping Policy Learning via Geometry-aware Curriculum and Iterative Generalist-Specialist Learning". [![arXiv](https://img.shields.io/badge/arXiv-2304.00464-b31b1b.svg)](https://arxiv.org/abs/2304.00464) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/PKU-EPIC/UniDexGrasp2)
- **UniDexGrasp**, "Universal Robotic Dexterous Grasping via Learning Diverse Proposal Generation and Goal-Conditioned Policy". [![arXiv](https://img.shields.io/badge/arXiv-2303.00938-b31b1b.svg)](https://arxiv.org/abs/2303.00938) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/PKU-EPIC/UniDexGrasp2)
- **GenDexGrasp**, "GenDexGrasp: Generalizable Dexterous Grasping". [![arXiv](https://img.shields.io/badge/arXiv-2210.00722-b31b1b.svg)](https://arxiv.org/abs/2210.00722) [![Project](https://img.shields.io/badge/Project-Page-green)](https://tongclass.ac.cn/publication/2022/gendexgrasp/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/tengyu-liu/GenDexGrasp)
- ⭐️ **ARCTIC**, "A Dataset for Dexterous Bimanual Hand-Object Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2204.13662-b31b1b.svg)](https://arxiv.org/abs/2204.13662) [![Project](https://img.shields.io/badge/Project-Page-green)](https://arctic.is.tue.mpg.de)

## Robot Hands and Hardware Platforms

Robot hands, hand-arm platforms, and platform papers that include design, sensing, actuation, or reproducibility details.

- **Aero Hand Open**, "Aero Hand Open: A Simulation-Ready Tendon-Driven Hand for Dexterous Manipulation Learning". [![arXiv](https://img.shields.io/badge/arXiv-2608.28578-b31b1b.svg)](https://arxiv.org/abs/2608.28578) [![Project](https://img.shields.io/badge/Project-Page-green)](https://tetheria.github.io/aero-hand-open/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/TetherIA/aero-hand-open)
- **Koala Gripper**, "Koala Gripper: Co-designing Robotic Grippers and Data-Capture Devices for Scaling Dexterous Manipulation Learning". [![arXiv](https://img.shields.io/badge/arXiv-2608.20546-b31b1b.svg)](https://arxiv.org/abs/2608.20546) [![Project](https://img.shields.io/badge/Project-Page-green)](https://koalagripper.rai-inst.com/)
- **Handroid**, "Bridging Dexterous Hand and Humanoid". [![arXiv](https://img.shields.io/badge/arXiv-2607.16187-b31b1b.svg)](https://arxiv.org/abs/2607.16187) [![Project](https://img.shields.io/badge/Project-Page-green)](https://handroid.org/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ruoguliii/handroid)
- **MIDAS Hand**, "Modular Low-Impedance Direct-Drive Anthropomorphic Sensing Hand". [![arXiv](https://img.shields.io/badge/arXiv-2607.14487-b31b1b.svg)](https://arxiv.org/abs/2607.14487) [![Project](https://img.shields.io/badge/Project-Page-green)](https://midas-hand.com/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/midas-hand-org/midas_hand_api)
- **DexLink Hand**, "DexLink Hand: A Compact, Affordable, 16-DOF Linkage-Driven Hand with Human-Like Dexterity". [![arXiv](https://img.shields.io/badge/arXiv-2606.17418-b31b1b.svg)](https://arxiv.org/abs/2606.17418)
- **SyLink Hand**, "A Synergy-Inspired Linkage-Driven Anthropomorphic Hand for Human-Like Dexterity". [![arXiv](https://img.shields.io/badge/arXiv-2606.14250-b31b1b.svg)](https://arxiv.org/abs/2606.14250)
- **CRAFT Hand**, "A Tendon-Driven Hand with Hybrid Hard-Soft Compliance". [![arXiv](https://img.shields.io/badge/arXiv-2603.12120-b31b1b.svg)](https://arxiv.org/abs/2603.12120)
- **ByteDexter Hand**, from "Dexterous Teleoperation of 20-DoF ByteDexter Hand via Human Motion Retargeting". [![arXiv](https://img.shields.io/badge/arXiv-2507.03227-b31b1b.svg)](https://arxiv.org/abs/2507.03227) [![Project](https://img.shields.io/badge/Project-Page-green)](https://byte-dexter.github.io/)
- **RAPID Hand**, "A Robust, Affordable, Perception-Integrated, Dexterous Manipulation Platform for Generalist Robot Autonomy". [![arXiv](https://img.shields.io/badge/arXiv-2506.07490-b31b1b.svg)](https://arxiv.org/abs/2506.07490)
- **Tactile SoftHand-A**, "Tactile SoftHand-A: 3D-Printed, Tactile, Highly-underactuated, Anthropomorphic Robot Hand with an Antagonistic Tendon Mechanism". [![arXiv](https://img.shields.io/badge/arXiv-2406.12731-b31b1b.svg)](https://arxiv.org/abs/2406.12731) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/SoutheastWind/Tactile_SoftHand_A)
- ⭐️ **LEAP Hand**, "LEAP Hand: Low-Cost, Efficient, and Anthropomorphic Hand for Robot Learning". [![arXiv](https://img.shields.io/badge/arXiv-2309.06440-b31b1b.svg)](https://arxiv.org/abs/2309.06440) [![Project](https://img.shields.io/badge/Project-Page-green)](https://leap-hand.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/leap-hand/LEAP_Hand_API)
- **All the Feels / DManus**, "All the Feels: A dexterous hand with large-area tactile sensing". [![arXiv](https://img.shields.io/badge/arXiv-2210.15658-b31b1b.svg)](https://arxiv.org/abs/2210.15658) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/roboticsbenchmarks/platforms/dmanus)

## Datasets, Benchmarks, and Simulators

Resources for training, evaluating, or simulating dexterous hand-object manipulation.

### HOI and Dexterous Demonstration Datasets

- **SharpaDex v1.0**, "SharpaDex v1.0: Large-Scale Bimanual Dexterous Manipulation Demonstrations", a real-world dataset with synchronized visual, tactile, state, action, and language data. [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/Sharpa-Robotics/SharpaDex-v1.0)
- **EgoExplorer**, "EgoExplorer: A Vision-Motion-Touch Observatory for Human Loco-Manipulation In Situ". [![arXiv](https://img.shields.io/badge/arXiv-2610.18872-b31b1b.svg)](https://arxiv.org/abs/2610.18872) [![Project](https://img.shields.io/badge/Project-Page-green)](https://internrobotics.github.io/egoexplorer.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Toolkit-blue)](https://github.com/InternRobotics/EgoExplorer) [![Dataset](https://img.shields.io/badge/Dataset-Mini_Release-yellow)](https://huggingface.co/datasets/InternRobotics/EgoExplorer) Gated one-hour mini release; full collection forthcoming.
- **HandEdit**, "HandEdit: A Unified Benchmark for Egocentric Human-to-Robot Dexterous Hand Image Editing". [![arXiv](https://img.shields.io/badge/arXiv-2608.12122-b31b1b.svg)](https://arxiv.org/abs/2608.12122) [![Project](https://img.shields.io/badge/Project-Page-green)](https://handedit.github.io/)
- ⭐️ **EgoInfinity**, "EgoInfinity: A Web-Scale 4D Hand-Object Interaction Data Engine for Any-View Robot Retargeting and Video-to-Action Robot Learning". [![arXiv](https://img.shields.io/badge/arXiv-2606.17385-b31b1b.svg)](https://arxiv.org/abs/2606.17385) [![Project](https://img.shields.io/badge/Project-Page-green)](https://rice-robotpi-lab.github.io/EgoInfinity/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Rice-RobotPI-Lab/EgoInfinity) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/Rice-RobotPI-Lab/egoinfinity)
- ⭐️ **EgoVerse**, "An Ecosystem for Curating, Accessing, and Learning from Human Data for Robot Learning". [![arXiv](https://img.shields.io/badge/arXiv-2604.07607-b31b1b.svg)](https://arxiv.org/abs/2604.07607) [![Project](https://img.shields.io/badge/Project-Page-green)](https://egoverse.ai/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/GaTech-RL2/EgoVerse)
- **UniDex-Dataset**, from "UniDex: A Robot Foundation Suite for Universal Dexterous Hand Control from Egocentric Human Videos". [![arXiv](https://img.shields.io/badge/arXiv-2603.22264-b31b1b.svg)](https://arxiv.org/abs/2603.22264)
- ⭐️ **EmbodMoCap**, "Embodied Motion Capture: 4D Human Reconstruction in Everyday Environments". [![arXiv](https://img.shields.io/badge/arXiv-2602.23205-b31b1b.svg)](https://arxiv.org/abs/2602.23205) [![Project](https://img.shields.io/badge/Project-Page-green)](https://wenjiawang0312.github.io/projects/embodmocap/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/WenjiaWang0312/EmbodMocap)
- **DexterCap**, "DexterCap: An Affordable and Automated System for Capturing Dexterous Hand-Object Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2601.05844-b31b1b.svg)](https://arxiv.org/abs/2601.05844)
- ⭐️ **DexWild**, "DexWild: Dexterous Human Interactions for In-the-Wild Robot Policies". [![arXiv](https://img.shields.io/badge/arXiv-2505.07813-b31b1b.svg)](https://arxiv.org/abs/2505.07813) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexwild.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/dexwild/dexwild) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/boardd/dexwild-dataset)
- ⭐️ **HOT3D**, "Hand and Object Tracking in 3D from Egocentric Multi-View Videos". [![arXiv](https://img.shields.io/badge/arXiv-2411.19167-b31b1b.svg)](https://arxiv.org/abs/2411.19167) [![Project](https://img.shields.io/badge/Project-Page-green)](https://facebookresearch.github.io/hot3d/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/facebookresearch/hot3d)
- ⭐️ **DexMimicGen**, "DexMimicGen: Automated Data Generation for Bimanual Dexterous Manipulation via Imitation Learning". [![arXiv](https://img.shields.io/badge/arXiv-2410.24185-b31b1b.svg)](https://arxiv.org/abs/2410.24185) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexmimicgen.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/NVlabs/dexmimicgen) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/MimicGen/dexmimicgen_datasets)
- ⭐️ **DexCap**, "DexCap: Scalable and Portable Mocap Data Collection System for Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2403.07788-b31b1b.svg)](https://arxiv.org/abs/2403.07788) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-cap.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/j96w/DexCap) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/chenwangj/DexCap-Data)
- ⭐️ **ARCTIC**, "A Dataset for Dexterous Bimanual Hand-Object Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2204.13662-b31b1b.svg)](https://arxiv.org/abs/2204.13662) [![Project](https://img.shields.io/badge/Project-Page-green)](https://arctic.is.tue.mpg.de)
- **DexYCB**, "DexYCB: A Benchmark for Capturing Hand Grasping of Objects". [![arXiv](https://img.shields.io/badge/arXiv-2104.04631-b31b1b.svg)](https://arxiv.org/abs/2104.04631) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dex-ycb.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/NVlabs/dex-ycb-toolkit)

### Dexterous Grasping Datasets

- **DexGraspNet 2.0**, "DexGraspNet 2.0: Learning Generative Dexterous Grasping in Large-scale Synthetic Cluttered Scenes". [![arXiv](https://img.shields.io/badge/arXiv-2410.23004-b31b1b.svg)](https://arxiv.org/abs/2410.23004) [![Project](https://img.shields.io/badge/Project-Page-green)](https://pku-epic.github.io/DexGraspNet2.0/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/PKU-EPIC/DexGraspNet2) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/lhrlhr/DexGraspNet2.0)
- **DexGraspNet**, "DexGraspNet: A Large-Scale Robotic Dexterous Grasp Dataset for General Objects Based on Simulation". [![arXiv](https://img.shields.io/badge/arXiv-2210.02697-b31b1b.svg)](https://arxiv.org/abs/2210.02697) [![Project](https://img.shields.io/badge/Project-Page-green)](https://pku-epic.github.io/DexGraspNet/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/PKU-EPIC/DexGraspNet)

### Dexterous Manipulation Benchmarks and Simulators

- **HandsOn**, "HandsOn: A Large-Scale Simulation Benchmark for Generalizable Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2610.26765-b31b1b.svg)](https://arxiv.org/abs/2610.26765) [![Project](https://img.shields.io/badge/Project-Page-green)](https://llltttwww.github.io/HandsOn-website/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/TsinghuaC3I/HandsOn) [![Dataset](https://img.shields.io/badge/Dataset-PhysX-yellow)](https://huggingface.co/datasets/Cyan666/HandsOn-Datasets) Newton dataset forthcoming.
- **BiDex-100**, "BiDex-100: A Comprehensive Benchmark for Bimanual Dexterous Manipulation Across 100+ Simulation Tasks". [![arXiv](https://img.shields.io/badge/arXiv-2610.25459-b31b1b.svg)](https://arxiv.org/abs/2610.25459) [![Project](https://img.shields.io/badge/Project-Page-green)](https://bidex-100.github.io/BiDex-100/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/robbyant-research/BiDex-100) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/Robbyant-Research/BiDex-100)
- **LabDex**, "LabDex: A Hierarchical Benchmark for Dexterous Manipulation in Laboratories". [![arXiv](https://img.shields.io/badge/arXiv-2608.18618-b31b1b.svg)](https://arxiv.org/abs/2608.18618)
- **H2R-Bench**, "H2R-Bench: Benchmarking Human-to-Robot Manipulation Video Generation in World Models". [![arXiv](https://img.shields.io/badge/arXiv-2608.13049-b31b1b.svg)](https://arxiv.org/abs/2608.13049)
- **DexVerse**, "A Modular Benchmark for Multi-Task, Multi-Embodiment Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.08751-b31b1b.svg)](https://arxiv.org/abs/2607.08751) [![Project](https://img.shields.io/badge/Project-Page-green)](https://ycyao216.github.io/DexVerse.site) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ycyao216/DexVerse)
- **DexHOI2Sim**, "Replicate MANO Hand-Object Interactions in MuJoCo and IsaacGym and Evaluate Grasp Success". [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/taeyunwoo/DexHOI2Sim)
- **DexJoCo**, "DexJoCo: A Benchmark and Toolkit for Task-Oriented Dexterous Manipulation on MuJoCo". [![arXiv](https://img.shields.io/badge/arXiv-2605.16257-b31b1b.svg)](https://arxiv.org/abs/2605.16257) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexjoco.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/brave-eai/dexjoco) [![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/DexJoCo/DexJoCo-Datasets-LeRobot)
- **POMDAR**, "A Benchmark of Dexterity for Anthropomorphic Robotic Hands". [![arXiv](https://img.shields.io/badge/arXiv-2604.09294-b31b1b.svg)](https://arxiv.org/abs/2604.09294) [![Project](https://img.shields.io/badge/Project-Page-green)](https://srl-ethz.github.io/POMDAR/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/srl-ethz/pomdar_benchmark)
- **DexH2R**, "DexH2R: A Benchmark for Dynamic Dexterous Grasping in Human-to-Robot Handover". [![arXiv](https://img.shields.io/badge/arXiv-2506.23152-b31b1b.svg)](https://arxiv.org/abs/2506.23152) [![Project](https://img.shields.io/badge/Project-Page-green)](https://dexh2r.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/4DVLab/DexH2R)
- **Bi-DexHands**, "Towards Human-Level Bimanual Dexterous Manipulation with Reinforcement Learning". [![arXiv](https://img.shields.io/badge/arXiv-2206.08686-b31b1b.svg)](https://arxiv.org/abs/2206.08686) [![Project](https://img.shields.io/badge/Project-Page-green)](https://pku-marl.github.io/DexterousHands/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/PKU-MARL/DexterousHands)
- ⭐️ **Adroit / DAPG**, "Learning Complex Dexterous Manipulation with Deep Reinforcement Learning and Demonstrations". [![arXiv](https://img.shields.io/badge/arXiv-1709.10087-b31b1b.svg)](https://arxiv.org/abs/1709.10087) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sites.google.com/view/deeprl-dexterous-manipulation) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/aravindr93/hand_dapg) [![Benchmark](https://img.shields.io/badge/Benchmark-D4RL-orange)](https://github.com/Farama-Foundation/D4RL/wiki/Tasks#Adroit)

### Tactile Datasets and Simulators

- **TactiDex**, "A Real-World Tactile-Guided Benchmark for Human-Like Dexterous Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2607.09190-b31b1b.svg)](https://arxiv.org/abs/2607.09190) [![Project](https://img.shields.io/badge/Project-Page-green)](https://tactidex.github.io/)
- ⭐️ **Tactile Genesis**, "Tactile Genesis: Exploring Tactile Sensors at Scale for Learning Dexterous Tasks". [![arXiv](https://img.shields.io/badge/arXiv-2606.22332-b31b1b.svg)](https://arxiv.org/abs/2606.22332) [![Project](https://img.shields.io/badge/Project-Page-green)](https://neuroagents-lab.github.io/2026-tactile-genesis/)
- **HT-Bench**, "HT-Bench: Benchmarking and Learning Dexterous Full-Hand Tactile Representations with Egocentric Vision". [![arXiv](https://img.shields.io/badge/arXiv-2606.19161-b31b1b.svg)](https://arxiv.org/abs/2606.19161)
- **Sparsh / TacBench**, "Sparsh: Self-supervised Touch Representations for Vision-based Tactile Sensing". [![arXiv](https://img.shields.io/badge/arXiv-2410.24090-b31b1b.svg)](https://arxiv.org/abs/2410.24090) [![Project](https://img.shields.io/badge/Project-Page-green)](https://sparsh-ssl.github.io/)
- **TacSL**, "A Library for Visuotactile Sensor Simulation and Learning". [![arXiv](https://img.shields.io/badge/arXiv-2408.06506-b31b1b.svg)](https://arxiv.org/abs/2408.06506) [![Project](https://img.shields.io/badge/Project-Page-green)](https://iakinola23.github.io/tacsl/)

## Open-Source Tools and Tutorials

Reusable codebases, simulators, robot assets, and implementation references for building dexterous-hand research pipelines.

### Retargeting and Teleoperation Toolkits

- ⭐️ **Dex Retargeting**, a Python toolkit for translating human hand motion to robot hand motion. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/dexsuite/dex-retargeting)
- **AnyTeleop**, a general vision-based dexterous arm-hand teleoperation system. [![Project](https://img.shields.io/badge/Project-Page-green)](https://yzqin.github.io/anyteleop/)
- **OPEN TEACH**, a VR-based teleoperation and demonstration collection framework for robotic manipulation. [![Project](https://img.shields.io/badge/Project-Page-green)](https://open-teach.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/aadhithya14/Open-Teach)
- ⭐️ **Open-TeleVision**, a teleoperation framework with immersive active visual feedback. [![Project](https://img.shields.io/badge/Project-Page-green)](https://robot-tv.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/OpenTeleVision/TeleVision)
- **DexMachina**, a functional retargeting codebase and benchmark for bimanual dexterous manipulation. [![Project](https://img.shields.io/badge/Project-Page-green)](https://project-dexmachina.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/MandiZhao/dexmachina)

### Simulation and Robot Assets

- ⭐️ **Isaac Lab / Isaac Gym Envs**, GPU-accelerated robot-learning frameworks and benchmark environments for reinforcement learning, imitation learning, motion planning, and sim-to-real pipelines. [![Paper](https://img.shields.io/badge/Paper-Isaac_Lab-purple)](https://arxiv.org/abs/2511.04831) [![Paper](https://img.shields.io/badge/Paper-Isaac_Gym-purple)](https://arxiv.org/abs/2108.10470) [![GitHub](https://img.shields.io/badge/GitHub-IsaacLab-blue)](https://github.com/isaac-sim/IsaacLab) [![GitHub](https://img.shields.io/badge/GitHub-IsaacGymEnvs-blue)](https://github.com/isaac-sim/IsaacGymEnvs)
- ⭐️ **ManiSkill**, a GPU-parallelized robot learning simulator and benchmark. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/mani-skill/ManiSkill)
- **SAPIEN**, a physics-rich embodied AI simulation platform. [![Project](https://img.shields.io/badge/Project-Page-green)](https://sapien.ucsd.edu/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/haosulab/SAPIEN)
- ⭐️ **MuJoCo Menagerie**, a curated collection of high-quality MuJoCo robot models. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/google-deepmind/mujoco_menagerie)
- **Dex URDF**, a collection of URDF models for dexterous hands and objects. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/dexsuite/dex-urdf)
- **robot_descriptions.py**, Python loaders for open-source robot descriptions across robotics frameworks. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/robot-descriptions/robot_descriptions.py)
- **LEAP Hand API**, the official API for controlling LEAP Hand. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/leap-hand/LEAP_Hand_API)

### Tactile and Sensing Toolkits

- **TacSL**, a visuotactile sensor simulation and learning library. [![Project](https://img.shields.io/badge/Project-Page-green)](https://iakinola23.github.io/tacsl/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/iakinola23/tacsl)
- **TACTO**, a simulator for vision-based tactile sensors. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/facebookresearch/tacto)
- **Tactile Gym 2.0**, a PyBullet suite for tactile reinforcement learning and sim-to-real experiments. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/ac-93/tactile_gym)
- **AnySkin Interface**, the interfacing repository for the AnySkin tactile sensor. [![Project](https://img.shields.io/badge/Project-Page-green)](https://any-skin.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/raunaqbhirangi/anyskin)
- **Sparsh**, a self-supervised touch representation codebase for vision-based tactile sensing. [![Project](https://img.shields.io/badge/Project-Page-green)](https://sparsh-ssl.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/facebookresearch/sparsh)

### Hand and HOI Utility Libraries

- **manotorch**, a differentiable MANO hand model layer in PyTorch with anatomy-consistent utilities. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/lixiny/manotorch)
- **manopth**, a differentiable MANO hand model layer for PyTorch. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/hassony2/manopth)
- ⭐️ **HaMeR**, a 3D hand mesh recovery codebase for monocular hand reconstruction. [![Project](https://img.shields.io/badge/Project-Page-green)](https://geopavlakos.github.io/hamer/) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/geopavlakos/hamer)
- **NVIDIA Video-to-Data Reconstruction**, Docker-based modules for video depth, segmentation, mesh generation, pose tracking, human body modeling, HOI object reconstruction, and egocentric hand reconstruction. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/nvidia-isaac/video_to_data/tree/main/reconstruction)
- **hand_tracking_toolkit**, utilities for loading Meta hand-object datasets and evaluating hand tracking. [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/facebookresearch/hand_tracking_toolkit)

## Citation

If you find this repository useful, please consider citing it:

```bibtex
@misc{awesome_dexterous_hands,
  title  = {Awesome Dexterous Hands},
  author = {Kai Cheng},
  year   = {2026},
  url    = {https://github.com/CyanHaze/Awesome-Dexterous-Hands}
}
```
