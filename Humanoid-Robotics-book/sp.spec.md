# Physical AI & Humanoid Robotics Course - Specification Summary

**Feature**: 001-physical-ai-course
**Branch**: `001-physical-ai-course`
**Status**: Specification Complete, Research Complete
**Last Updated**: 2025-12-07

---

## Quick Links

- **Full Specification**: [specs/001-physical-ai-course/spec.md](specs/001-physical-ai-course/spec.md)
- **Implementation Plan**: [specs/001-physical-ai-course/plan.md](specs/001-physical-ai-course/plan.md)
- **Research Findings**: [specs/001-physical-ai-course/research.md](specs/001-physical-ai-course/research.md)

---

## Course Overview

**Title**: Physical AI & Humanoid Robotics: From Simulation to Embodied Intelligence

**Goal**: Bridge the gap between digital AI and physical embodiment by teaching students to design, simulate, and deploy humanoid robots capable of natural human interactions.

**Duration**: 13 weeks (Quarter system)
**Target Audience**: CS/Engineering students (junior/senior level), AI/ML practitioners, Robotics engineers

---

## Course Structure

### 4 Core Modules

#### Module 1: The Robotic Nervous System (ROS 2) - Weeks 3-5
- ROS 2 Nodes, Topics, and Services
- Bridging Python Agents to ROS controllers using rclpy
- Understanding URDF for humanoids
- **Project**: Complete ROS 2 package with sensor-processing-actuator pipeline

#### Module 2: The Digital Twin (Gazebo & Unity) - Weeks 6-7
- Physics simulation in Gazebo (gravity, collisions, friction)
- High-fidelity rendering in Unity
- Sensor simulation: LiDAR, Depth Cameras, IMUs
- **Project**: Custom simulation environment with working robot

#### Module 3: The AI-Robot Brain (NVIDIA Isaac) - Weeks 8-10
- NVIDIA Isaac Sim: Photorealistic simulation and synthetic data
- Isaac ROS: Hardware-accelerated VSLAM and navigation
- Nav2: Path planning for bipedal humanoid movement
- **Project**: Perception pipeline with Isaac-based object detection

#### Module 4: Vision-Language-Action (VLA) - Weeks 11-13
- Voice-to-Action: OpenAI Whisper for voice commands
- Cognitive Planning: LLMs translate natural language to ROS 2 actions
- **Capstone**: Autonomous humanoid receives voice command, plans path, navigates obstacles, identifies object, manipulates it

---

## Learning Outcomes

Upon completion, students will be able to:

✅ Design and implement ROS 2-based robotic systems
✅ Create and simulate robots in Gazebo, Unity, and Isaac Sim
✅ Develop perception pipelines using cameras, LiDAR, and IMUs
✅ Implement path planning and navigation algorithms
✅ Design humanoid kinematics and locomotion controllers
✅ Integrate LLMs for natural language robot control
✅ Deploy AI models on edge devices (Jetson platform)
✅ Transfer policies from simulation to real hardware

---

## Hardware Requirements

### Economy Jetson Student Kit (~$700)

| Component | Model | Cost |
|-----------|-------|------|
| Compute | NVIDIA Jetson Orin Nano Super (8GB) | $249 |
| Camera | Intel RealSense D435i | $349 |
| Microphone | ReSpeaker USB Mic Array v2.0 | $69 |
| Storage | microSD 128GB High Endurance | $30 |
| **Total** | | **$697** |

### Workstation (Cloud Alternative)

- **Instance**: AWS g5.2xlarge (A10G GPU, 24GB VRAM)
- **Cost**: ~$1.50/hour × 120 hours = $180/quarter
- **OS**: Ubuntu 22.04 LTS
- **Software**: ROS 2 Humble, Gazebo, Isaac Sim pre-installed

### Robot Platforms (Shared Lab Resources)

- **Proxy Option**: Unitree Go2 Quadruped (~$2,800)
- **Humanoid Option**: Unitree G1 (~$16,000)
- **Access Model**: 2-3 units shared by class of 20-30 students

---

## Key Success Criteria

**SC-001**: Students can independently create and deploy a functional ROS 2 package with 3+ communicating nodes within 2 hours

**SC-004**: Students implement Visual SLAM that achieves pose estimation accuracy within 5cm over 100m trajectory in simulation

**SC-007**: Students demonstrate LLM task planning that correctly decomposes complex commands into valid ROS 2 action sequences

**SC-008**: Students complete capstone project where robot successfully executes voice-commanded object manipulation with 80% success rate

**SC-009**: Students deploy trained models to Jetson edge device achieving real-time inference (minimum 10 FPS for vision models)

**SC-015**: Course completion time fits within 13-week quarter with 10-15 hours per week of student effort

---

## Assessment Structure

| Component | Weight | Format |
|-----------|--------|--------|
| ROS 2 Package Development | 25% | Module 1 Project |
| Gazebo Simulation Implementation | 25% | Module 2 Project |
| Isaac Perception Pipeline | 25% | Module 3 Project |
| Capstone: Autonomous Humanoid with Conversational AI | 25% | Final Project |

**Grading Breakdown per Project**:
- Functionality (Automated Tests): 40%
- Code Quality: 20%
- Design Document: 20%
- Live Demonstration: 20%
- Hardware Bonus: +10% extra credit (optional)

---

## Technology Stack

**Languages**: Python 3.10+, Markdown, YAML/XML
**Core Frameworks**: ROS 2 Humble LTS
**Simulation**: Gazebo Harmonic, Unity 2022 LTS, NVIDIA Isaac Sim 4.0+
**AI/ML**: PyTorch 2.0+, OpenAI Whisper, Modern Robotics library
**Deployment**: Ubuntu 22.04 (workstation), Ubuntu 20.04 (Jetson)
**Development**: Git/GitHub, Docker, VSCode/PyCharm, pytest

---

## Course Delivery Infrastructure

**LMS**: Canvas or Moodle (syllabus, grades, submissions)
**Code Collaboration**: GitHub Classroom (version control, automated testing)
**Cloud Compute**: AWS Academy (g5.2xlarge instances with student credits)
**Communication**: Discord (Q&A, office hours, peer collaboration)
**Video Content**: YouTube (lectures, lab tutorials, tool demonstrations)
**Lab Access**: Google Calendar booking system for shared robot platforms

---

## Book Structure (26 Chapters)

### Part I: Foundations of Physical AI (Weeks 1-2) - 3 chapters
### Part II: The Robotic Nervous System (Weeks 3-5) - 4 chapters
### Part III: The Digital Twin (Weeks 6-7) - 3 chapters
### Part IV: The AI-Robot Brain (Weeks 8-10) - 4 chapters
### Part V: Vision-Language-Action (Weeks 11-13) - 5 chapters
### Part VI: Real-World Deployment - 3 chapters
### Part VII: Capstone Projects - 4 chapters

**Total Content**: 26 chapters, 40+ hands-on labs, 200+ code examples, 50+ simulation environments

---

## Pedagogical Approach

**Framework**: Hybrid combining:
- Bloom's Taxonomy (Remember → Understand → Apply → Analyze → Evaluate → Create)
- Constructivist learning (hands-on knowledge construction)
- Cognitive Apprenticeship (modeling → coaching → scaffolding → fading)
- Flipped classroom elements (theory before lab, application during lab)

**Chapter Structure**:
1. Learning Objectives (Bloom's levels stated)
2. Conceptual Overview (30-40%): Theory with examples
3. Technical Deep Dive (40-50%): Implementation details
4. Hands-On Lab (10-15%): Guided scaffolded exercises
5. Debugging Guide: Common errors and solutions
6. Review Questions: Self-assessment
7. Further Reading: Advanced topics

---

## Risk Mitigation Strategies

**Hardware Accessibility**: Cloud alternatives, loan programs, shared lab resources
**Software Complexity**: Progressive abstraction, one platform per module
**Cost Management**: Economy kit under $700, cloud credits, open-source tools
**Reality Gap**: Sim-to-real workflow, domain randomization, validation protocols
**Rapid AI Evolution**: Provider-agnostic patterns, annual curriculum updates

---

## Current Status

✅ **Phase 0: Specification** - Complete
✅ **Phase 0: Research** - Complete (8 research topics investigated)
⏳ **Phase 1: Design & Contracts** - Ready to start
⏳ **Phase 2: Task Breakdown** - Pending
⏳ **Implementation** - Pending

---

## Next Steps

1. **Phase 1 Design**: Create data models, contracts (chapter/lab/rubric templates), quickstart guide
2. **Task Breakdown**: Use `/sp.tasks` to decompose implementation into actionable tasks
3. **Content Creation**: Begin developing chapters, labs, code examples
4. **Infrastructure Setup**: Configure GitHub Classroom, AWS, Discord, LMS integration
5. **Pilot Testing**: Run sample labs with small group before full deployment

---

## Contact & Resources

**Specification Documents**: See `specs/001-physical-ai-course/` directory
**Prompt History**: See `history/prompts/001-physical-ai-course/` for development log
**Book Constitution**: See `BOOK_CONSTITUTION.md` for educational philosophy and complete book outline

---

*This specification follows Spec-Driven Development methodology. All decisions documented with rationale, alternatives considered, and risk mitigation strategies.*
