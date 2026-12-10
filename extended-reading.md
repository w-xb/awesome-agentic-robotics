# Extended Reading

This archive preserves papers and resources moved out of the main README during the 2026-08-27 curation pass. Entries remain grouped by their former canonical topic and retain their original official links.

> Inclusion here does not imply low research quality. These works are adjacent, narrower, more incremental, less directly agentic, or less established under the main list's current selection criteria.

## Surveys and Position Papers

- \[2026.8] ComBodied Agents: a New Paradigm of Human-Centric Agentic AI [paper](https://arxiv.org/abs/2608.10915)
- \[2026.4] Vision-and-Language Navigation for UAVs: A Survey of Progress, Challenges and a Research Roadmap [paper](https://arxiv.org/abs/2604.13614)
- \[2025.8] Agentic LLM-based robotic systems for real-world applications [paper](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1605405/full)

## Self-Evolving Embodied Agents

These adjacent works study self-evolution at narrower layers or provide useful digital and systems precedents for the main-list entries. The main list's layer key applies here as well.

**Layer key.** `skill/library` · `policy/data` · `harness/scaffold` · `memory/context` · `objective/verifier`. Digital-world and transient adaptations are identified in the descriptions.

- \[2026.8] You Don't Need To Stay in The Loop: An Agentic Robotics Loop for Robot-Policy Improvement [paper](https://arxiv.org/abs/2608.07555) — Applies coding-agent controller/worker patterns, evidence gates, and recoverable transactions to robot-policy improvement, emphasizing auditable orchestration rather than autonomous checkpoint selection.
- \[2026.7] RoboTTT: Context Scaling for Robot Policies [paper](https://arxiv.org/abs/2607.15275) [project](https://research.nvidia.com/labs/gear/robottt/) — Uses test-time training and fast weights to compress long visuomotor histories, enabling on-the-fly policy adaptation without persistent harness or skill-library updates.
- \[2026.6] Playful Agentic Robot Learning [paper](https://arxiv.org/abs/2606.19419) — Uses autonomous play to generate tasks, collect trials, verify outcomes, and distill robot-code policies into a persistent skill library before evaluation.
- \[2026.6] Recover, Discover, Plan: Learning Skills and Concepts from Robot Failures [paper](https://arxiv.org/abs/2606.18328) — Learns reusable skills and concepts from robot failures by linking recovery, discovery, and planning into a failure-to-capability pathway.
- \[2026.5] SkillOpt: Executive Strategy for Self-Evolving Agent Skills [paper](https://arxiv.org/abs/2605.23904) — Optimizes executable agent skills with bounded edits and held-out acceptance, providing a digital program-level template for embodied skill evolution.
- \[2026.4] Evolvable Embodied Agent for Robotic Manipulation via Long Short-Term Reflection and Optimization [paper](https://arxiv.org/abs/2604.13533) — Updates short- and long-term prompts from visual and action consistency signals while keeping the foundation model and action library fixed; a memory/context-level precursor.
- \[2026.2] AutoHarness: improving LLM agents by automatically synthesizing a code harness [paper](https://arxiv.org/abs/2603.03329) — Synthesizes a persistent code harness from environment feedback to filter illegal actions, offering a direct but text-game-only precedent for embodied runtime governance.
- \[2026.2] Self-Supervised Bootstrapping of Action-Predictive Embodied Reasoning [paper](https://arxiv.org/abs/2602.08167) — Refines embodiment-specific reasoning from action-predictive evidence and distills it into training data across multiple robot forms, without external rewards or human annotation.
- \[2025.6] SEEA-R1: Tree-Structured Reinforcement Fine-Tuning for Self-Evolving Embodied Agents [paper](https://arxiv.org/abs/2506.21669) — Uses tree-structured policy optimization and a multimodal generative reward model to improve embodied reasoning under sparse, delayed feedback.
- \[2025.5] Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents [paper](https://arxiv.org/abs/2505.22954) [code](https://github.com/jennyzzt/dgm) — Mutates and evaluates agent source code in an archive of candidate systems, demonstrating open-ended scaffold evolution with sandboxed coding benchmarks.
- \[2025.4] SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills [paper](https://arxiv.org/abs/2504.07079) — Discovers, practices, and distills reusable API skills for web agents, providing a digital precedent for embodied skill libraries and cross-agent transfer.
- \[2025.2] EvoFlow: Evolving Diverse Agentic Workflows On The Fly [paper](https://arxiv.org/abs/2502.07373) — Evolves a diverse population of agent workflows through retrieval, crossover, mutation, and niching, suggesting a population-based route to embodied harness search.
- \[2024.8] Automated Design of Agentic Systems [paper](https://arxiv.org/abs/2408.08435) [project](https://shengranhu.com/ADAS) — Uses meta-agent programming to search executable agent designs, including prompts, tools, and workflows, establishing a general scaffold-evolution formulation.
- \[2023.5] Voyager: An Open-Ended Embodied Agent with Large Language Models [paper](https://arxiv.org/abs/2305.16291) — Automatically discovers, debugs, and stores executable code skills in Minecraft; a digital-world antecedent for persistent skill-library evolution rather than a physical-robot result.

## Agentic Robotics Architectures

- \[2026.6] Agentic Neuro-Symbolic Planning and Commissioning for Human-in-the-Loop Industrial Robotics with Digital Twins [paper](https://arxiv.org/abs/2606.08214)
- \[2026.4] Long-Term Memory for VLA-based Agents in Open-World Task Execution [paper](https://arxiv.org/abs/2604.15671)
- \[2026.4] ROSClaw: A Hierarchical Semantic-Physical Framework for Heterogeneous Multi-Agent Collaboration [paper](https://arxiv.org/abs/2604.04664) [project](https://www.rosclaw.io/) [code](https://github.com/ros-claw/rosclaw)
- \[2026.3] RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks [paper](https://arxiv.org/abs/2603.11558) [code](https://github.com/RoboClaw-Robotics/RoboClaw)
- \[2026.2] Agentic AI for Robot Control: Flexible but still Fragile [paper](https://arxiv.org/abs/2602.13081) [project](https://dfki-ni.github.io/AGENTS-MAKE-2026/) [code](https://github.com/DFKI-NI/mobipick_labs)
- \[2026.2] PLanAR: Planning-Language-Grounded Agentic Reasoning for Robot Manipulation [paper](https://arxiv.org/abs/2602.01662) [project](https://planar-robot.github.io/)
- \[2025.5] RoBridge: A Hierarchical Architecture Bridging Cognition and Execution for General Robotic Manipulation [paper](https://arxiv.org/abs/2505.01709) [project](https://abliao.github.io/RoBridge/) [code](https://github.com/abliao/RoBridge)
- \[2025.3] CLEA: Closed-Loop Embodied Agent for Enhancing Task Execution in Dynamic Environments [paper](https://arxiv.org/abs/2503.00729) [project](https://sp4595.github.io/CLEA/) [code](https://github.com/SP4595/CLEA-Closed-Loop-Embodied-Agent)

## Agentic VLA and Embodied Foundation Models

- \[2026.7] TurboVLA: Real-Time Vision-Language-Action Model at 32 Hz on an RTX 4090 with <1 GB VRAM [paper](https://arxiv.org/abs/2607.27205)
- \[2026.7] RynnBrain 1.1: Towards More Capable and Generalizable Embodied Foundation Model [paper](https://arxiv.org/abs/2607.17977) [code](https://github.com/alibaba-damo-academy/RynnBrain)

## Embodied Memory

- \[2026.7] Dual Latent Memory in Vision-Language-Action Models for Robotic Manipulation [paper](https://arxiv.org/abs/2607.07608)
- \[2026.6] eMEM: A Hybrid Spatio-Temporal Memory System For Embodied Agents [paper](https://arxiv.org/abs/2606.03374)
- \[2026.3] ReMem-VLA: Empowering Vision-Language-Action Model with Memory via Dual-Level Recurrent Queries [paper](https://arxiv.org/abs/2603.12942)
- \[2025.11] EchoVLA: Robotic Vision-Language-Action Model with Synergistic Declarative Memory for Mobile Manipulation [paper](https://arxiv.org/abs/2511.18112)
- \[2025.11] Searching in Space and Time: Unified Memory-Action Loops for Open-World Object Retrieval [paper](https://arxiv.org/abs/2511.14004) [project](https://amrl.cs.utexas.edu/STAR/) [code](https://github.com/ut-amrl/STAR)
- \[2025.9] Meta-Memory: Retrieving and Integrating Semantic-Spatial Memories for Robot Spatial Reasoning [paper](https://arxiv.org/abs/2509.20754) [project](https://itsbaymax.github.io/meta-memory.github.io/) [code](https://github.com/ItsBaymax/Meta-Memory)
- \[2025.8] RoboMemory: A Brain-inspired Multi-memory Agentic Framework for Lifelong Learning in Physical Embodied Systems [paper](https://arxiv.org/abs/2508.01415) [project](https://sp4595.github.io/robomemory/)
- \[2024.9] Embodied-RAG: General Non-parametric Embodied Memory for Retrieval and Generation [paper](https://arxiv.org/html/2409.18313v2)

## Planning and Reasoning

- \[2026.4] RoboAgent: Chaining Basic Capabilities for Embodied Task Planning [paper](https://arxiv.org/abs/2604.07774)
- \[2025.11] LLM-GROP: Visually Grounded Robot Task and Motion Planning with Large Language Models [paper](https://arxiv.org/abs/2511.07727)
- \[2025.9] Robix: A Unified Model for Robot Interaction, Reasoning and Planning [paper](https://arxiv.org/abs/2509.01106)
- \[2025.9] OmniEVA: Embodied Versatile Planner via Task-Adaptive 3D-Grounded and Embodiment-aware Reasoning [paper](https://arxiv.org/abs/2509.09332)
- \[2025.6] Unleashing Embodied Task Planning Ability in LLMs via Reinforcement Learning [paper](https://arxiv.org/abs/2506.23127)
- \[2025.3] LLM+MAP: Bimanual Robot Task Planning using Large Language Models and Planning Domain Definition Language [paper](https://arxiv.org/abs/2503.17309) [code](https://github.com/Kchu/LLM-MAP)
- \[2025.3] GraspCoT: Integrating Physical Property Reasoning for 6-DoF Grasping under Flexible Language Instructions [paper](https://arxiv.org/abs/2503.16013) [code](https://github.com/cxmomo/GraspCoT)
- \[2025.3] Safety Aware Task Planning via Large Language Models in Robotics [paper](https://arxiv.org/abs/2503.15707)
- \[2024.12] Multi-Modal Grounded Planning and Efficient Replanning For Learning Embodied Agents with A Few Examples [paper](https://arxiv.org/abs/2412.17288)
- \[2024.8] Autonomous Behavior Planning For Humanoid Loco-manipulation Through Grounded Language Model [paper](https://arxiv.org/abs/2408.08282)
- \[2024.7] LLaMAR: Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments [paper](https://arxiv.org/abs/2407.10031)
- \[2024.4] Long-horizon Locomotion and Manipulation on a Quadrupedal Robot with Large Language Models [paper](https://arxiv.org/abs/2404.05291)
- \[2024.3] CoPa: General Robotic Manipulation through Spatial Constraints of Parts with Foundation Models [paper](https://arxiv.org/abs/2403.08248)

## World Models and World-Action Models

- \[2026.6] MemoryWAM: Efficient World Action Modeling with Persistent Memory [paper](https://arxiv.org/abs/2606.20562)
- \[2026.6] NavWAM: A Navigation World Action Model for Goal-Conditioned Visual Navigation [paper](https://arxiv.org/abs/2606.13494)
- \[2026.6] WALL-WM: Carving World Action Modeling at the Event Joints [paper](https://arxiv.org/abs/2606.01955) [project](https://github.com/X-Square-Robot/wall-x)
- \[2026.5] GEM-4D: Geometry-Enhanced Video World Models for Robot Manipulation [paper](https://arxiv.org/abs/2605.22882)
- \[2026.5] Being-H0.7: A Latent World-Action Model from Egocentric Videos [paper](https://arxiv.org/abs/2605.00078)
- \[2026.4] MotuBrain: An Advanced World Action Model for Robot Control [paper](https://arxiv.org/abs/2604.27792)
- \[2026.3] ABot-PhysWorld: Interactive World Foundation Model for Robotic Manipulation with Physics Alignment [paper](https://arxiv.org/abs/2603.23376)
- \[2026.3] GigaWorld-Policy: An Efficient Action-Centered World--Action Model [paper](https://arxiv.org/abs/2603.17240)
- \[2026.3] MosaicMem: Hybrid Spatial Memory for Controllable Video World Models [paper](https://arxiv.org/abs/2603.17117) [project](https://mosaicmem.github.io/mosaicmem/)
- \[2026.3] ImagiNav: Scalable Embodied Navigation via Generative Visual Prediction and Inverse Dynamics [paper](https://arxiv.org/abs/2603.13833)
- \[2026.3] DiT4DiT: Jointly Modeling Video Dynamics and Actions for Generalizable Robot Control [paper](https://arxiv.org/abs/2603.10448) [project](https://dit4dit.github.io/)
- \[2026.2] World Action Models are Zero-shot Policies [paper](https://arxiv.org/html/2602.15922v1)
- \[2026.1] Causal World Modeling for Robot Control [paper](https://arxiv.org/abs/2601.21998) [project](https://technology.robbyant.com/lingbot-va) [code](https://github.com/Robbyant/lingbot-va)
- \[2025.3] Object-Centric World Model for Language-Guided Manipulation [paper](https://arxiv.org/abs/2503.06170)

## Verification and Self-Evaluation

- \[2026.5] SafeManip: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation [paper](https://arxiv.org/abs/2605.12386)
- \[2026.3] Action Draft and Verify: A Self-Verifying Framework for Vision-Language-Action Model [paper](https://arxiv.org/abs/2603.18091)
- \[2026.2] Metamorphic Testing of Vision-Language Action-Enabled Robots [paper](https://arxiv.org/abs/2602.22579)
- \[2026.2] From Knowing to Doing Precisely: A General Self-Correction and Termination Framework for VLA models [paper](https://arxiv.org/abs/2602.01811)
- \[2025.12] Guardian: Detecting Robotic Planning and Execution Errors with Vision-Language Models [paper](https://arxiv.org/abs/2512.01946)
- \[2025.11] ROVER: Regulator-Driven Robust Temporal Verification of Black-Box Robot Policies [paper](https://arxiv.org/abs/2511.17781)
- \[2025.5] Real-Time Verification of Embodied Reasoning for Generative Skill Acquisition [paper](https://arxiv.org/abs/2505.11175)
- \[2025.3] RoboGuard: Safety Guardrails for LLM-Enabled Robots [paper](https://arxiv.org/abs/2503.07885) [code](https://github.com/KumarRobotics/RoboGuard)
- \[2024.3] \[AAAI] Vision-Language Models for Robot Success Detection [paper](https://ojs.aaai.org/index.php/AAAI/article/view/30552/32714)

## Failure Detection and Recovery

- \[2026.2] ARMOR: Self-Refining Vision Language Model for Robotic Failure Detection and Reasoning [paper](https://arxiv.org/html/2602.12405v1)
- \[2025.3] STAR: A Foundation Model-driven Framework for Robust Task Planning and Failure Recovery in Robotic Systems [paper](https://arxiv.org/abs/2503.06060)
- \[2025.3] A Unified Framework for Real-Time Failure Handling in Autonomous Robots [paper](https://arxiv.org/html/2503.15202v2)

## Skill Calling, Tool Use, and Robot Execution Interfaces

- \[2026.3] ROSClaw: An OpenClaw ROS 2 Framework for Agentic Robot Control and Interaction [paper](https://arxiv.org/abs/2603.26997)
- \[2026.1] ALRM: Agentic LLM for Robotic Manipulation [paper](https://arxiv.org/abs/2601.19510)
- \[2025.4] SPECI: Skill Prompts based Hierarchical Continual Imitation Learning for Robot Manipulation [paper](https://arxiv.org/abs/2504.15561)
- \[2025.1] An Atomic Skill Library Construction Method for Data-Efficient Embodied Manipulation [paper](https://arxiv.org/abs/2501.15068)

## Long-Horizon Manipulation

- \[2026.4] HELM: Harness-Enhanced Long-horizon Memory for Vision-Language-Action Manipulation [paper](https://arxiv.org/abs/2604.18791)
- \[2026.3] Beyond Short-Horizon: VQ-Memory for Robust Long-Horizon Manipulation in Non-Markovian Simulation Benchmarks [paper](https://arxiv.org/abs/2603.09513)
- \[2026.3] Non-Markovian Long-Horizon Robot Manipulation via Keyframe Chaining [paper](https://arxiv.org/abs/2603.01465)

## Embodied Navigation Agents

- \[2026.6] EvoMemNav: Efficient Self-Evolving Fine-Grained Memory for Zero-Shot Embodied Navigation [paper](https://arxiv.org/abs/2606.03509)
- \[2026.5] Uni-LaViRA: Language-Vision-Robot Actions Translation for Unified Embodied Navigation [paper](https://arxiv.org/abs/2605.27582)
- \[2026.4] A Deployable Embodied Vision-Language Navigation System with Hierarchical Cognition and Context-Aware Exploration [paper](https://arxiv.org/abs/2604.21363)
- \[2026.3] ReMemNav: A Rethinking and Memory-Augmented Framework for Zero-Shot Object Navigation [paper](https://arxiv.org/abs/2603.26788)
- \[2026.3] OmniVLN: Omnidirectional 3D Perception and Token-Efficient LLM Reasoning for Visual-Language Navigation in Air-Ground Robots [paper](https://arxiv.org/abs/2603.17351)
- \[2026.3] EmergeNav: Structured Embodied Inference for Zero-Shot Vision-and-Language Navigation in Continuous Environments [paper](https://arxiv.org/abs/2603.16947)
- \[2026.3] AerialVLA: A Vision-Language-Action Model for Aerial Navigation with Online Dialogue [paper](https://ojs.aaai.org/index.php/AAAI/article/view/38878)
- \[2026.3] NaVLA^2: A Vision-Language-Audio-Action Model for Multimodal Instruction Navigation [paper](https://ojs.aaai.org/index.php/AAAI/article/view/38886)
- \[2026.1] VLingNav: Embodied Navigation with Adaptive Reasoning and Visual-Assisted Linguistic Memory [paper](https://arxiv.org/abs/2601.08665)
- \[2024.4] GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation [paper](https://arxiv.org/abs/2404.06609)
- \[2024.4] VLM-Social-Nav: Socially Aware Robot Navigation through Scoring Using Vision-Language Models [paper](https://arxiv.org/html/2404.00210v1)
- \[2023.10] Co-NavGPT: Multi-Robot Cooperative Visual Semantic Navigation using Large Language Models [paper](https://arxiv.org/abs/2310.07937)

## Human-Robot Interaction and Dialogue Agents

- \[2025.8] MICoBot: Mixed-Initiative Dialog for Human-Robot Collaborative Manipulation [paper](https://arxiv.org/html/2508.05535v1)
- \[2024.2] Conversational Language Models for Human-in-the-Loop Multi-Robot Coordination [paper](https://arxiv.org/abs/2402.19166)

## Benchmarks, Simulators, and Datasets

- \[2026.11] Elastra: A Simulation Framework for Elastic Bodies [paper](https://arxiv.org/abs/2611.15112) [code](https://github.com/WhymustIhaveaname/elastra)
- \[2025.10] NaviTrace: Evaluating Embodied Navigation of Vision-Language Models [paper](https://arxiv.org/abs/2510.06757)
- \[2024.6] RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots [paper](https://arxiv.org/abs/2406.02523)
- \[2023.8] BridgeData V2: A Dataset for Robot Learning at Scale [paper](https://arxiv.org/abs/2308.12952)

## Open-Source Systems and Frameworks

- \[2024.10] Dimensional OS: Agentic Operating System for Physical Space [project](https://dimensionalos.com/) [code](https://github.com/dimensionalOS/dimos)
- \[2023.11] RoboFlamingo: Vision-Language Foundation Models as Effective Robot Imitators [paper](https://arxiv.org/abs/2311.01378)

## Industrial Signals and Technical Reports

- \[2025.3] \[NVIDIA] GR00T N1: An Open Foundation Model for Generalist Humanoid Robots [paper](https://arxiv.org/abs/2503.14734) [code](https://github.com/Nvidia/Isaac-GR00T)
- \[2025.2] \[Figure] Helix [project](https://www.figure.ai/news/helix)
