# Research: Physical AI & Humanoid Robotics Course

**Feature**: 001-physical-ai-course
**Date**: 2025-12-07
**Status**: Complete
**Purpose**: Investigate key architecture decisions for course design

---

## R1: Pedagogical Frameworks for Hands-On Technical Education

### Question
What are proven instructional design patterns for teaching complex technical skills that combine theory, simulation, and hardware?

### Decision
**Adopt a hybrid framework combining**:
1. **Bloom's Taxonomy (Revised)** for learning objective progression
2. **Constructivist approach** with scaffolded hands-on labs
3. **Cognitive Apprenticeship model** for complex skill development
4. **Flipped classroom elements** for efficient lab time utilization

### Rationale

**Bloom's Taxonomy Application**:
- Provides clear progression: Remember → Understand → Apply → Analyze → Evaluate → Create
- Each chapter targets specific cognitive levels
- Early chapters focus on Remember/Understand (ROS 2 concepts)
- Middle chapters emphasize Apply/Analyze (simulation, debugging)
- Capstone targets Evaluate/Create (autonomous system design)

**Constructivist Learning**:
- Students actively construct knowledge through hands-on experience
- Aligns with robotics education where experimentation is essential
- Each lab builds incrementally on prior knowledge
- Errors and debugging become learning opportunities

**Cognitive Apprenticeship**:
- Expert modeling → Coaching → Scaffolding → Fading
- Instructor demonstrates complex task (e.g., Isaac Sim setup)
- Students attempt with guidance (structured lab exercises)
- Scaffolding gradually removed (challenge exercises, capstone)
- Particularly effective for multi-step technical processes

**Flipped Classroom Elements**:
- Theory/concepts delivered via reading before lab
- Lab time dedicated to application and problem-solving
- Maximizes face-to-face time for troubleshooting and mentoring
- Essential given 2-hour lab session constraints

### Alternatives Considered

**Fully Flipped Classroom**: Rejected due to:
- Requires high student self-discipline for pre-work
- Difficult to assess prerequisite knowledge before lab
- May disadvantage students with weaker reading comprehension

**Traditional Lecture-First**: Rejected due to:
- Passive learning ineffective for hands-on skills
- Limited lab time for complex robotics tasks
- Students forget lecture content by lab session

**Pure Discovery Learning**: Rejected due to:
- Too time-consuming for 13-week quarter
- Students may develop misconceptions without guidance
- Cognitive overload with complex tools (ROS 2, Isaac Sim)

### Implementation Notes

**Chapter Structure**:
```
1. Learning Objectives (Bloom's levels explicitly stated)
2. Conceptual Overview (30-40%): Theory with examples
3. Technical Deep Dive (40-50%): Implementation details, patterns
4. Hands-On Lab (10-15%): Guided scaffolded exercises
5. Debugging Guide: Common errors and solutions
6. Review Questions: Self-assessment of objectives
7. Further Reading: Advanced topics for Create-level learners
```

**Lab Progression Pattern**:
- **Guided Exercise**: Step-by-step instructions with verification points
- **Structured Challenge**: Goal provided, implementation approach students' choice
- **Open Challenge**: Goal only, students design full solution

**Assessment Alignment**:
- Labs test Apply level (can you use the tools?)
- Projects test Analyze/Evaluate (can you debug and optimize?)
- Capstone tests Create (can you design novel solutions?)

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Cognitive overload from multiple platforms (ROS 2 + Gazebo + Isaac) | High | High | Introduce one platform per module with 2-week mastery period before next |
| Students skip reading, arrive unprepared for labs | Medium | High | Brief (5-min) concept quiz at lab start; reading guides with focus questions |
| Scaffolding too rigid, limits exploration | Medium | Medium | Include optional "Challenge" exercises in every lab for advanced students |
| Theory-practice gap (reading vs doing) | Medium | High | Embed short video demonstrations (QR codes) showing theory in practice |

---

## R2: ROS 2 Education Best Practices

### Question
What are the most effective approaches for teaching ROS 2 to students with Python background but limited robotics experience?

### Decision
**Adopt progressive abstraction approach**:
1. Start with **single-node publishers/subscribers** (minimal ROS 2 concepts)
2. Progress to **multi-node systems** (topics, namespaces, remapping)
3. Introduce **services and actions** (synchronous vs asynchronous patterns)
4. Culminate with **full system integration** (launch files, parameters, lifecycle management)

**Emphasize Python-first approach** using rclpy exclusively (no C++ until advanced topics)

### Rationale

**Progressive Abstraction**:
- ROS 2 architecture is complex (DDS, QoS policies, lifecycle nodes)
- Students learn by doing before understanding architectural rationale
- Early success with simple pub/sub builds confidence
- Complexity introduced only when needed (QoS when dropping messages, lifecycle for state machines)

**Python-First Strategy**:
- Students already know Python, reduces cognitive load
- rclpy mirrors ROS 2 concepts directly (not a "dumbed down" wrapper)
- 90% of robotics prototyping happens in Python
- C++ reserved for performance-critical modules (optional advanced topic)

**Comparison to ROS 1**:
- ROS 2 is easier to teach (no master node confusion, native Python 3)
- Launch files more complex (Python vs XML) but more powerful
- QoS policies add complexity but reflect real-world challenges

### Alternatives Considered

**C++-First Approach**: Rejected due to:
- Steeper learning curve (build systems, pointers, CMake)
- Slower iteration during learning (compile time)
- Unnecessary for AI/ML students who primarily use Python

**Simultaneous Python + C++**: Rejected due to:
- Doubles teaching burden
- Students confuse syntax and patterns between languages
- Limited time in 13-week quarter

**ROS 1 Instead of ROS 2**: Rejected due to:
- ROS 1 EOL approaching (May 2025 for Noetic)
- Industry transitioning to ROS 2
- ROS 2 better for distributed systems (no master node single point of failure)

### Implementation Notes

**Module Sequence** (Weeks 3-5):

**Week 3: ROS 2 Fundamentals**
- Lab 1: Hello World node (minimal publisher)
- Lab 2: Talker-listener (pub/sub communication)
- Lab 3: Custom message types (interfaces)
- **Learning Outcome**: Students can create communicating nodes

**Week 4: Communication Patterns**
- Lab 4: Services for request-response (e.g., configuration queries)
- Lab 5: Actions for long-running tasks (e.g., navigation with feedback)
- Lab 6: Parameters for runtime configuration
- **Learning Outcome**: Students choose appropriate communication pattern for task

**Week 5: System Integration**
- Lab 7: Launch files (starting multi-node systems)
- Lab 8: URDF integration (robot description in RViz2)
- Project 1: Build complete ROS 2 package (sensor → processing → actuator pipeline)
- **Learning Outcome**: Students design multi-node robotic systems

**Key Teaching Patterns**:

1. **Start with Templates**: Provide boilerplate package structure
2. **Minimal Viable Example**: Every concept introduced with simplest possible code
3. **Then Complexify**: Add error handling, QoS, lifecycle after core concept understood
4. **Visual Feedback**: Heavy use of RViz2 and rqt tools for visualization
5. **Debugging Emphasis**: `ros2 topic echo`, `ros2 node info`, `ros2 bag` taught early

**Common Pitfalls to Address**:
- **Message passing by reference** (Python students expect this, but ROS uses copies)
- **Callback execution context** (understanding spin() and executors)
- **Package dependencies** (correctly specifying in package.xml and CMakeLists.txt)
- **Namespace confusion** (when to use /, ~, relative names)

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Students treat ROS 2 as "magic" without understanding | High | Medium | Require architecture diagrams in projects showing node communication graphs |
| Debugging distributed systems overwhelming | High | High | Provide systematic debugging checklist: 1) nodes running? 2) topics connected? 3) message frequency? 4) QoS match? |
| Launch file Python syntax confusing (not declarative like XML) | Medium | Medium | Provide launch file templates with extensive comments; focus on patterns not syntax |
| Students skip URDF understanding, copy-paste models | Medium | Medium | Project requires custom URDF with validation (joint limits, mass properties) |

---

## R3: Simulation Platform Trade-offs

### Question
How should we balance Gazebo (accessible, lightweight) vs Unity (high-fidelity rendering) vs Isaac Sim (AI-focused, GPU-intensive) for different learning objectives?

### Decision
**Use all three platforms with clear role differentiation**:

1. **Gazebo Harmonic**: Primary simulation platform (Weeks 6-7)
   - Role: Physics fundamentals, sensor simulation, ROS 2 integration
   - Use cases: Testing control algorithms, multi-robot systems, world building

2. **Unity (with Robotics Hub)**: Supplementary for vision tasks (Week 7)
   - Role: High-fidelity rendering for computer vision
   - Use cases: Camera simulation, photorealistic object detection training, human-robot interaction visualization

3. **NVIDIA Isaac Sim**: Advanced AI training platform (Weeks 8-10)
   - Role: Synthetic data generation, hardware-accelerated perception, sim-to-real
   - Use cases: Domain randomization, large-scale dataset generation, RTX ray-traced rendering

### Rationale

**Platform Specialization Strategy**:
- Each platform excels in different areas
- Students learn trade-offs (accessibility vs. fidelity vs. AI integration)
- Real-world robotics uses multiple simulation tools
- Prepares students for industry where tool selection matters

**Gazebo as Foundation**:
- Open-source, widely adopted in ROS community
- Excellent ROS 2 integration (ros_gz_bridge)
- Lightweight enough for all students' hardware
- Best documentation and community support
- SDF format teaches physics simulation concepts

**Unity for Visual Fidelity**:
- Game engine rendering superior to Gazebo for vision tasks
- Unity Robotics Hub provides ROS-Unity bridge
- Familiar to students with game development background
- Easier to create interactive demos and visualizations
- Free for educational use

**Isaac Sim for AI**:
- Built on NVIDIA Omniverse (USD format, industry standard for 3D assets)
- Hardware-accelerated perception (CUDA-based sensors)
- Synthetic data generation at scale (1000s of labeled images/sec)
- Domain randomization for sim-to-real transfer
- Isaac ROS packages (hardware-accelerated VSLAM, Nav2)
- Represents cutting-edge of Physical AI

### Alternatives Considered

**Gazebo Only**: Rejected due to:
- Limited rendering quality affects vision model training
- No hardware acceleration for perception
- Less representative of industry AI workflows

**Isaac Sim Only**: Rejected due to:
- Requires RTX GPU (excludes students with older hardware)
- Steeper learning curve (USD, Omniverse concepts)
- Less community support than Gazebo
- Missing weeks 6-7 would skip physics fundamentals

**MuJoCo or PyBullet**: Rejected due to:
- Primarily for reinforcement learning, not general robotics
- Limited ROS integration
- Less industry adoption in production systems

**Webots**: Rejected due to:
- Smaller community than Gazebo
- Less clear future trajectory
- Fewer ROS 2 integration examples

### Implementation Notes

**Platform Selection Matrix**:

| Learning Objective | Platform | Rationale |
|-------------------|----------|-----------|
| Understand physics simulation (gravity, collision, friction) | Gazebo | Best physics debugging tools, transparent parameter tuning |
| Build custom worlds and environments | Gazebo | SDF format easier to hand-edit than Unity scenes |
| Test ROS 2 navigation stack | Gazebo | Native ros_gz_bridge, Nav2 tutorials use Gazebo |
| Train object detection models | Unity or Isaac | High-quality rendering, automatic annotation |
| Generate synthetic datasets (10k+ images) | Isaac Sim | GPU-accelerated, domain randomization built-in |
| Implement Visual SLAM | Isaac Sim | Hardware-accelerated via Isaac ROS |
| Test multi-robot coordination | Gazebo | Lightweight enough to run 5-10 robots simultaneously |
| Demonstrate to non-technical audience | Unity | Best visual quality, interactive controls |

**Asset Portability Strategy**:
- Robot models: Maintain URDF source, export to SDF (Gazebo) and USD (Isaac)
- Environments: Simple worlds in SDF, complex scenes in Unity/Isaac
- Provide conversion scripts and documentation for common patterns

**Weekly Progression**:
- **Week 6**: Gazebo worlds, sensor plugins, physics tuning
- **Week 7**: Gazebo + Unity bridge, compare rendering quality
- **Weeks 8-10**: Isaac Sim primary, Gazebo for lightweight testing

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Context switching overhead between platforms | High | Medium | Provide unified mental model: All platforms simulate physics + sensors, differ in implementation |
| Isaac Sim installation failures (NVIDIA drivers, RTX requirements) | High | High | Mandatory pre-quarter setup verification; cloud alternative (AWS g5 instances) for failed installs |
| Asset conversion errors (URDF → SDF → USD) | Medium | Medium | Provide validated conversion scripts; maintain "blessed" example models that work across platforms |
| Students default to easiest platform (Gazebo), skip advanced tools | Medium | Medium | Projects explicitly require Isaac Sim features (domain randomization, Isaac ROS packages) |
| Unity learning curve for non-game developers | Medium | Low | Provide pre-built Unity scenes, focus on ROS bridge not Unity editor skills |

---

## R4: Edge AI Deployment Pedagogy

### Question
What is the optimal approach for teaching sim-to-real transfer and edge deployment without requiring every student to have physical robots?

### Decision
**Adopt tiered hardware access model**:

1. **Tier 1 (All Students)**: Personal Jetson Orin Nano Dev Kit (~$250) + RealSense camera (~$350)
   - **Ownership**: Each student receives or purchases economy kit
   - **Use**: Week 1-12 development, edge inference learning
   - **Skills**: Model deployment, resource optimization, sensor integration

2. **Tier 2 (Lab Access)**: Shared robot platforms (Unitree Go2 or equivalent)
   - **Ownership**: Department owns 2-3 units for class of 20-30
   - **Use**: Scheduled lab sessions weeks 11-13, capstone demonstrations
   - **Access**: Sign-up system, 2-hour time slots, pairs/groups
   - **Skills**: Sim-to-real gap, physical debugging, safety protocols

3. **Tier 3 (Cloud Alternative)**: Remote robot access via web interface
   - **Ownership**: Cloud-hosted simulation + optional remote lab robots
   - **Use**: Students without local hardware access
   - **Access**: Web-based Jupyter notebooks, VNC to cloud workstations
   - **Skills**: Same as Tier 1/2 but with added latency awareness

### Rationale

**Universal Jetson Access Critical**:
- Edge AI deployment is core learning objective
- Students must experience resource constraints (memory, compute)
- $600 total (Jetson + camera) within student budget for most institutions
- Can be reused across multiple courses (edge AI, IoT, embedded systems)
- Provides take-home capability for flexible learning

**Shared Robot Model Realistic**:
- $3k-$16k per robot platform prohibitively expensive per student
- Real-world robotics labs also use shared expensive hardware
- Time-sharing teaches professional skills (scheduling, coordination)
- 2-3 robots sufficient for cohort of 20-30 (simulation primary development)

**Sim-to-Real Emphasis**:
- Most development happens in simulation (90% of time)
- Physical robot time focused on validation and gap-closing
- Students learn to simulate realistically to minimize real-world iterations
- Industry workflow: develop in sim, test in sim, validate on hardware

### Alternatives Considered

**Every Student Gets Full Robot**: Rejected due to:
- Cost prohibitive ($3k-$16k per student)
- Space requirements (storage, charging, operation)
- Maintenance burden (broken parts, software updates)
- Unnecessary for learning objectives (simulation covers 90%)

**Simulation Only (No Physical Hardware)**: Rejected due to:
- Misses critical "Physical AI" learning objective
- Students don't experience reality gap
- No exposure to sensor noise, latency, safety concerns
- Reduces student motivation (want to see real robot)

**Cloud Robots Only**: Rejected due to:
- Network latency prevents reactive behaviors
- Students don't learn edge deployment (everything runs in cloud)
- Dependent on internet connectivity
- Doesn't teach resource-constrained optimization

**Personal Quadcopters or Cheap Kits**: Rejected due to:
- Safety concerns with flying robots indoors
- Cheap kits (Raspberry Pi based) can't run Isaac ROS
- Maintenance nightmare (crashes, broken propellers)
- Doesn't match humanoid robotics focus

### Implementation Notes

**Lab Access Management**:

**Scheduling System**:
- Google Calendar or Calendly for robot time slot sign-ups
- 2-hour slots minimum (setup + experiment + teardown)
- Pairs or groups of 3 encouraged (peer learning, safety observers)
- Mandatory pre-lab simulation validation (must pass sim tests before hardware access)

**Lab Safety Protocol**:
- Safety briefing before first physical robot access
- E-stop button procedures
- Robot behavior boundaries (geo-fencing in software)
- Buddy system (never operate alone)
- Incident reporting form

**Sim-to-Real Workflow**:

```
1. Design in Simulation (Gazebo/Isaac)
2. Validate with Synthetic Data (Isaac Sim datasets)
3. Deploy to Jetson + RealSense (Desk Testing)
   - Sensor reading validation
   - Inference speed benchmarking
   - Resource utilization profiling
4. Deploy to Physical Robot (Lab Session)
   - Controlled environment first (empty floor)
   - Progressive complexity (add obstacles)
   - Capture failure modes for sim improvement
5. Iterate: Update simulation based on real-world failures
```

**Capstone Demonstrations**:
- Each team gets 1-2 robot sessions before demo day
- Demo day: 10-minute setup + 5-minute demonstration + 5-minute Q&A
- Backup plan: If robot fails, demo in simulation counts (50% penalty)
- Evaluation: Functionality (does it work?), robustness (handles errors?), innovation

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Jetson supply chain issues (chip shortages) | Medium | High | Order kits 3 months before quarter; maintain 5-unit buffer stock; cloud alternative ready |
| Students break expensive robots | Medium | High | Mandatory safety training; start-of-quarter security deposit ($50 refundable); comprehensive insurance |
| Scheduling conflicts for limited robot time | High | Medium | Priority system: Capstone groups > module projects > exploration; weekend/evening access with staff approval |
| Reality gap larger than expected (sim doesn't predict real behavior) | High | Medium | Teach this as feature not bug; capstone includes "gap analysis" deliverable identifying 3+ sources of discrepancy |
| Students without Jetson can't do edge deployment | Low | High | Department loan program (10 units for short-term checkout); cloud Jetson simulation via NVIDIA Cloud Services |

---

## R5: LLM Integration for Robotics

### Question
How should we teach Vision-Language-Action integration given rapid evolution of foundation models?

### Decision
**Adopt provider-agnostic API approach with focus on interaction patterns**:

1. **Week 11-12**: Teach fundamental VLA concepts and architecture patterns (model-agnostic)
2. **Week 13**: Hands-on implementation using OpenAI API (GPT-4 Turbo + Whisper)
3. **Course Materials**: Abstract "LLM API" interface that can swap providers
4. **Alternative Implementations**: Provide examples for local models (Ollama, llama.cpp)

**Future-Proofing Strategy**:
- Teach **interaction patterns** (prompt engineering, tool use, error handling) not model-specific quirks
- Emphasize **evaluation metrics** (task success rate, latency, cost) over model names
- Document **provider comparison** (OpenAI, Anthropic, local models) with trade-offs

### Rationale

**Rapid Evolution Reality**:
- Foundation models improve every 3-6 months
- Course materials must remain relevant for 2-3 years
- Specific model details (GPT-4 vs GPT-5, context length) will change
- **Solution**: Focus on principles that transcend specific models

**OpenAI as Default**:
- Most accessible API (simple, well-documented)
- Whisper for speech recognition (open source, can run locally)
- GPT-4 Turbo currently best for reasoning and tool use
- Established track record in robotics research (SayCan, Code as Policies)

**Local Model Alternative Important**:
- Cost control (API calls add up for class of 30)
- Privacy (no data sent to external servers)
- Latency (local inference faster than API calls)
- Teaches deployment trade-offs (performance vs cost vs privacy)

**VLA Architecture Focus**:
```
Voice Input → Speech-to-Text → LLM (Task Planning) → Action Primitives → Robot
          ←   Text-to-Speech ←  Status Updates    ←   Sensor Feedback ←
```
- Components abstracted (plug different STT, LLM, TTS)
- Students learn integration patterns, not implementation details

### Alternatives Considered

**Single LLM Provider Only**: Rejected due to:
- Provider lock-in (what if OpenAI changes pricing/access?)
- Doesn't teach trade-offs and engineering decisions
- Students unprepared for different employers' tool choices

**Local Models Only (Ollama, LLaMA)**: Rejected due to:
- Setup complexity (model downloads, GPU requirements)
- Performance gap vs commercial APIs (reasoning, instruction following)
- Reliability issues (memory leaks, crashes) frustrate beginners

**Build Custom LLM From Scratch**: Rejected due to:
- Out of scope (this is robotics course, not LLM training course)
- Requires months and massive compute budget
- Students learn integration, not model development

**Wait Until VLA Models Stabilize**: Rejected due to:
- Will never fully stabilize (continuous improvement)
- Industry already deploying (students need skills now)
- Core patterns stable even if models improve

### Implementation Notes

**Module 4 Structure (Weeks 11-13)**:

**Week 11: Natural Language for Robotics**
- Lecture: LLM fundamentals, prompt engineering, tool use
- Lab: Prompt engineering for task decomposition ("Clean the room" → action sequence)
- Reading: Papers (SayCan, Code as Policies, RT-2)

**Week 12: Multimodal Interaction**
- Lecture: Vision-language models, speech recognition, speech synthesis
- Lab: Implement voice-to-action pipeline (Whisper → GPT → ROS actions)
- Lab: Vision-language grounding (point to object in image)

**Week 13: Capstone Integration**
- Project: Full VLA system (voice command → plan → navigate → manipulate → report back)
- Evaluation: Task success rate, latency, robustness to paraphrasing

**Abstraction Layer Design**:

```python
# Abstract LLM interface students implement
class LLMPlanner:
    def plan_actions(self, task: str, context: dict) -> List[Action]:
        """Convert natural language task to action sequence"""
        pass

    def replan(self, task: str, error: str, context: dict) -> List[Action]:
        """Replan given error/failure"""
        pass

# Implementations provided
class OpenAIPlanner(LLMPlanner):  # Uses GPT-4 API
class OllamaPlanner(LLMPlanner):  # Uses local Llama model
class MockPlanner(LLMPlanner):     # For testing without API
```

**Cost Management**:
- Instructor API key for demos (cost-controlled)
- Students get free tier credits (OpenAI $5 free, usually sufficient)
- Rate limiting (max 100 requests/student/week)
- Local fallback (Ollama) when hitting rate limits
- Encourage prompt optimization (fewer tokens = lower cost)

**Key Teaching Points**:
1. **Prompt Engineering**: Few-shot examples, chain-of-thought, constrained output format
2. **Tool Use**: LLM calls robot APIs (move, grasp, look), not generates code
3. **Error Handling**: LLM re-plans when action fails, doesn't give up
4. **Evaluation**: Measure task completion, not just "did LLM respond"
5. **Limitations**: LLMs hallucinate, need verification before robot execution

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| OpenAI changes API pricing/access during quarter | Medium | High | Maintain local model alternative ready; budget buffer for unexpected costs |
| Model outputs unsafe commands (move through obstacle) | Medium | High | Safety layer validates LLM outputs before execution; sanity checks (joint limits, collision detection) |
| Students spend API budget early in quarter | Low | Medium | Rate limiting per student; warning emails at 50% and 75% usage; free local alternative |
| Course materials obsolete in 1 year (GPT-5 released, capabilities change) | High | Medium | Annual update cycle; focus on patterns not capabilities; community contributions for model updates |
| LLM performance insufficient for tasks (hallucination, parsing errors) | Medium | Medium | Lower expectations (60% task success acceptable); teach debugging strategies; "blame the prompt not the model" |

---

## R6: Assessment and Rubric Design

### Question
How do we create objective, measurable assessments for hands-on robotics projects that account for hardware variability?

### Decision
**Adopt multi-tier assessment strategy**:

1. **Automated Functional Tests** (40% of grade): Pass/fail test suite in simulation
2. **Code Quality Review** (20%): Automated linting + manual review of architecture
3. **Design Document** (20%): Architecture decisions, trade-offs, alternatives considered
4. **Live Demonstration** (20%): Present working system (simulation or hardware)

**Rubric Structure**: Category-based with 4 levels (Exemplary, Proficient, Developing, Beginning)

### Rationale

**Simulation-Based Grading Primary**:
- Hardware variability (broken sensors, battery levels, floor friction) creates unfairness
- Simulation provides controlled, reproducible environment
- Industry practice: Most testing happens in simulation before hardware
- Students can iterate freely without equipment scheduling constraints

**Code Quality Emphasized**:
- Robotics software must be maintainable (systems run for years)
- Good code → easier debugging → faster iteration
- Prepares students for code reviews in industry
- Teaches professional engineering practices

**Design Documentation**:
- Forces students to think architecturally before implementing
- Demonstrates understanding beyond "got it working"
- Valuable artifact for portfolios
- Reveals thought process (useful for partial credit)

**Live Demo Optional But Encouraged**:
- Demonstrates confidence and robustness
- Exciting for students (showcase work)
- Hardware demo optional (simulation demo required)
- Hardware bonus: +10% extra credit for physical robot success

### Alternatives Considered

**Hardware Demo Required**: Rejected due to:
- Equipment scheduling bottleneck
- Punishes students for equipment failures outside their control
- Creates stress and inequity (some students more equipment access)

**Fully Automated Grading Only**: Rejected due to:
- Can't assess design quality, only outcomes
- Students optimize for tests, not learning
- Doesn't evaluate professional skills (documentation, communication)

**Peer Review Primary**: Rejected due to:
- Inconsistent grading standards
- Requires training students on rubrics (time-consuming)
- Grade inflation (friends grade friends)
- Valuable as supplement, not primary assessment

**Self-Assessment**: Rejected due to:
- Students poor at evaluating own work objectively
- Not accepted by registrar for official grades
- Useful for reflection, not summative assessment

### Implementation Notes

**Rubric Template** (Applied to each project):

**Category 1: Functionality (40 points)**
| Level | Description | Points |
|-------|-------------|--------|
| Exemplary | All requirements met + graceful error handling + edge cases | 36-40 |
| Proficient | All core requirements met, minor issues in edge cases | 32-35 |
| Developing | Most requirements met, functionality gaps in core features | 24-31 |
| Beginning | Partial implementation, major functionality missing | 0-23 |

**Category 2: Code Quality (20 points)**
| Level | Description | Points |
|-------|-------------|--------|
| Exemplary | Clean architecture, comprehensive docstrings, type hints, follows ROS 2 best practices | 18-20 |
| Proficient | Clear structure, adequate documentation, mostly follows conventions | 16-17 |
| Developing | Inconsistent style, minimal documentation, some antipatterns | 12-15 |
| Beginning | Poor structure, undocumented, hard to understand | 0-11 |

**Category 3: Design Document (20 points)**
| Level | Description | Points |
|-------|-------------|--------|
| Exemplary | Architecture diagram, trade-offs discussed, alternatives analyzed, failure modes identified | 18-20 |
| Proficient | Clear architecture, trade-offs mentioned, basic alternative analysis | 16-17 |
| Developing | Basic diagram, limited justification, no alternatives | 12-15 |
| Beginning | Incomplete or missing design rationale | 0-11 |

**Category 4: Demonstration (20 points)**
| Level | Description | Points |
|-------|-------------|--------|
| Exemplary | Flawless demo, handles edge cases, explains design choices clearly | 18-20 |
| Proficient | Successful demo, minor issues, adequate explanation | 16-17 |
| Developing | Demo partially works, struggles with edge cases, unclear explanation | 12-15 |
| Beginning | Demo fails or not presented | 0-11 |

**Hardware Bonus**: +10 points for successful hardware demonstration (extra credit, not required)

**Automated Test Suite Example** (Module 1 ROS 2 Project):

```python
# Test file: test_perception_pipeline.py
import pytest
from ros2_test_utils import launch_node, check_topic_published

def test_sensor_node_publishes():
    """Verify sensor node publishes data at required rate"""
    node = launch_node('sensor_node')
    assert check_topic_published('/sensor/data', min_rate=10.0, timeout=5.0)

def test_processing_node_transforms_data():
    """Verify processing node correctly transforms sensor data"""
    # Publish mock sensor data
    # Check processed output matches expected transformation
    pass

def test_full_pipeline_latency():
    """Verify end-to-end latency < 100ms"""
    # Measure time from sensor input to actuator command
    pass
```

**Grading Workflow**:
1. Student submits GitHub repo link (code + design doc)
2. Automated tests run via GitHub Actions (immediate feedback)
3. TA manual review (code quality, design doc) - 1 week
4. Student signs up for demo slot (optional, 15 minutes)
5. Grades posted with rubric filled out (detailed feedback)

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Test suite doesn't cover all requirements | Medium | High | Provide test suite to students upfront (TDD approach); students can run locally before submission |
| Students game tests without understanding | Medium | Medium | Manual code review catches this; design doc requires explanation of approach |
| Grading workload too high for TAs | High | High | Automated tests reduce 40% of grading; TA training on rubrics (consistency); peer review supplement for feedback |
| Rubric levels ambiguous (grade disputes) | Medium | Medium | Provide example projects at each rubric level; detailed descriptors; grade appeals process |
| Hardware demos create scheduling nightmare | Low | Low | Hardware demos are extra credit only; scheduled during finals week when more flexible |

---

## R7: Hardware Cost Optimization

### Question
What is the minimal viable hardware configuration that maintains learning quality while achieving ~$700 target per student?

### Decision
**Economy Jetson Student Kit** (~$700 total):

| Component | Model | Cost | Justification |
|-----------|-------|------|---------------|
| Compute | NVIDIA Jetson Orin Nano Super Dev Kit (8GB) | $249 | 40 TOPS, sufficient for Isaac ROS packages, WiFi included |
| Camera | Intel RealSense D435i | $349 | RGB-D with IMU, industry standard, excellent ROS 2 support |
| Microphone | ReSpeaker USB Mic Array v2.0 | $69 | Far-field voice capture, 6-mic array, good SNR |
| Storage | Samsung microSD 128GB High Endurance | $30 | Fast read/write, survives frequent ROS logging |
| **Total** | | **$697** | Within $700 target |

**Workstation Solution**: Cloud-based (AWS g5.2xlarge) instead of $3k+ local RTX machine
- **Cost**: ~$1.50/hour × 120 hours/quarter = $180 (institution pays or student stipend)
- **Advantage**: Accessible from any laptop, no OS restrictions
- **Trade-off**: Network latency, but acceptable for simulation work

### Rationale

**Jetson Orin Nano Super**: New model (2024) drops price from $499 → $249 while increasing performance
- 40 TOPS sufficient for real-time vision models (YOLO, VSLAM)
- 8GB RAM minimum for Isaac ROS nodes (16GB NX model adds $400, not worth it for education)
- WiFi included saves $50-100 external module
- Same architecture as industry edge devices (learning transfers)

**RealSense D435i**: No cheaper alternative with comparable quality
- Compared to ZED ($449, more expensive), Oak-D ($199, less mature drivers)
- RealSense has best ROS 2 integration (librealsense2 library)
- Built-in IMU critical for VSLAM
- Depth accuracy sufficient for tabletop manipulation

**ReSpeaker Mic Array**: Necessary for speech recognition in noisy environments
- Compared to cheap USB mics ($20): Far-field performance unusable beyond 1m
- Compared to Seeed ReSpeaker Mic Array v2.0 ($69) vs Studio ($299): v2.0 sufficient for education
- 6-mic beamforming enables voice commands across room (3-5m range)

**No Robot in Basic Kit**: Robots too expensive for universal student purchase
- Cheapest viable robots: Unitree Go2 (~$2,800), Hiwonder humanoid (~$600 but limited)
- **Solution**: Shared lab robots (2-3 units for class) + focus on edge computing without body
- Students build "brains without bodies" - still learn Physical AI concepts

**Cloud Workstation**: More cost-effective than local RTX machine for students
- RTX 4070 Ti PC (~$2,500) vs 120 hours AWS ($180)
- Students don't need high-end gaming PC for other courses
- Institutional purchase (reserved instances or GPU credits) lowers cost further
- Alternative: Computer lab with 10-15 RTX machines (shared resource)

### Alternatives Considered

**Raspberry Pi 4/5 Instead of Jetson**: Rejected due to:
- Insufficient compute for Isaac ROS (no hardware acceleration)
- Can run ROS 2 but not AI workloads (defeats "Physical AI" purpose)
- Saves $150 but eliminates core learning objectives

**Jetson Nano (Original) Instead of Orin Nano**: Rejected due to:
- Maxwell GPU (2015 era), incompatible with modern Isaac ROS
- Only 4GB RAM, insufficient for AI models
- Price similar ($149) but 10x slower than Orin Nano

**Azure Kinect or ZED Camera Instead of RealSense**: Rejected due to:
- Azure Kinect discontinued (EOL 2023)
- ZED more expensive ($449) without clear educational benefit
- RealSense dominant in ROS community (more tutorials, examples)

**Skip Microphone, Use Laptop Mic**: Rejected due to:
- Laptop mics unusable beyond 1m (background noise, echo)
- Voice interface is Module 4 core feature
- $69 vs $0 savings not worth compromising learning objective

**Local RTX Workstation Requirement**: Rejected due to:
- $2,500+ out of reach for many students
- OS restrictions (Isaac Sim requires Ubuntu 22.04, many students have Mac/Windows)
- Underutilized asset (only used for this course)
- Cloud more flexible, pay-per-use model

### Implementation Notes

**Institutional Purchase Options**:

**Option A: Student Purchase (Direct)**
- Students buy components individually (Amazon, Newegg, Seeed)
- Advantage: Students keep equipment after course
- Disadvantage: Upfront cost barrier, shipping delays

**Option B: Institutional Bulk Order**
- University orders 30 kits at once (potential volume discount 5-10%)
- Distribute to students at start of quarter
- Advantage: Uniform hardware, guaranteed availability
- Disadvantage: Capital outlay, logistics management

**Option C: Equipment Rental**
- Students pay $150 "rental fee", return equipment at end
- University maintains inventory, reuses across quarters
- Advantage: Reduces student cost, university maintains assets
- Disadvantage: Breakage tracking, cleaning, logistics

**Recommended**: Hybrid (A + C)
- Students who can afford buy and keep (majority)
- Loan program for students with financial hardship (10-15 units)

**Cloud Workstation Setup**:

**AWS EC2 Instance Spec**:
- Instance Type: g5.2xlarge
- GPU: NVIDIA A10G (24GB VRAM)
- vCPU: 8
- RAM: 32GB
- Storage: 500GB EBS (gp3)
- Cost: ~$1.50/hour on-demand, ~$0.50/hour spot instances

**Pre-configured AMI**:
- Ubuntu 22.04 LTS
- NVIDIA drivers + CUDA 12.0
- ROS 2 Humble + Isaac Sim
- JupyterHub for student access
- Auto-shutdown after 2 hours idle (cost control)

**Access Method**:
- Students SSH or use NoMachine/VNC for GUI
- Jupyter notebooks for code development
- RViz and Gazebo forwarded via X11

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Jetson supply chain shortages (semiconductor) | Medium | High | Order 3 months ahead; maintain 10% buffer stock; AWS Jetson simulation alternative |
| RealSense discontinuation (Intel exit) | Low | High | Stockpile units; develop Oak-D alternative materials; deprecate gracefully over 2-3 years |
| AWS costs exceed budget (students abuse resources) | Medium | High | Auto-shutdown idle instances; spending alerts at 80% budget; student quotas (120 hours max) |
| Hardware breakage (drops, static damage) | Medium | Medium | Insurance or replacement fund ($100/student deposit, refundable); teach ESD safety |
| Students can't afford $700 kit | Low | High | Loan program (10-15 units); payment plans; scholarship fund; cloud-only alternative (no Jetson, simulation-only) |

**Cost Reduction Strategies for Future**:
- **Used equipment market**: 2-year-old Jetsons at 50% cost (risk: no warranty)
- **Component substitution**: Oak-D camera ($199) when mature drivers available
- **Cloud credits**: Apply for AWS Educate, NVIDIA Education credits (free/discounted)
- **Departmental ownership**: University buys, students don't (eliminates $700 barrier but adds logistics)

---

## R8: Course Delivery Infrastructure

### Question
What technical infrastructure is needed to support 20-30 students with mixed hardware access (local RTX workstations, cloud instances, shared robots)?

### Decision
**Adopt multi-layer infrastructure**:

1. **Learning Management System (LMS)**: Canvas or Moodle
   - Syllabus, readings, assignment submission
   - Gradebook integration
   - Announcements and deadlines

2. **Code Collaboration**: GitHub Classroom
   - Starter code distribution (template repositories)
   - Student submission via pull requests
   - Automated testing with GitHub Actions
   - Version control teaching (industry standard)

3. **Cloud Compute**: AWS Academy Lab Environment
   - g5.2xlarge instances with pre-configured AMI
   - Student budget: 120 hours per quarter
   - Auto-shutdown and spending alerts
   - Alternative: University-managed OpenStack cluster

4. **Communication**: Discord Server
   - Q&A channels by module
   - Lab session voice channels
   - TA office hours scheduling
   - Peer collaboration space
   - Faster than email, more organized than Slack

5. **Physical Lab**: Robot booking system
   - Google Calendar for time slots (2-hour blocks)
   - Safety check-in/out procedure
   - Video recording for demos (auto-upload to Google Drive)

6. **Video Content**: YouTube (unlisted playlist)
   - Lecture recordings
   - Lab walkthroughs
   - Tool tutorials (Gazebo, Isaac Sim, RViz)
   - QR codes in textbook link to relevant videos

### Rationale

**Canvas/Moodle**: Institutional standard, integrations work
- Students familiar with LMS from other courses
- Registrar integration for official grades
- Assignment submission audit trail
- Not optimal for code, but fine for readings/grades

**GitHub Classroom**: Best practice for code education
- Industry workflow (students learn Git)
- Automated CI/CD teaches DevOps
- Public profiles for student portfolios
- Free for education (unlimited private repos)

**AWS Academy**: Educational credits available
- Students get free credits (~$100)
- Instructor gets classroom management tools
- Pre-built AMIs for common setups
- Alternative: Azure for Students, GCP Education (similar offerings)

**Discord**: Superior to Slack for education
- Persistent chat history (Slack free tier limits messages)
- Voice channels for remote lab sessions
- Emoji reactions for quick help ("I'm stuck too")
- Integrations (GitHub notifications, office hours bots)
- Free unlimited users

**Google Calendar**: Simple, accessible
- No custom booking system to maintain
- Students can view availability easily
- Conflicts visible (double-booking prevention)

**YouTube**: Free, unlimited storage
- Better compression than Panopto or Echo360
- Students can watch at 2x speed
- Closed captions auto-generated
- QR code linking easy

### Alternatives Considered

**Custom LMS (Build Own)**: Rejected due to:
- Development and maintenance burden
- Students already fatigued by fragmented tools
- Institutional support requires official LMS integration

**GitLab Instead of GitHub**: Rejected due to:
- GitHub dominant in industry (better for portfolios)
- GitHub Classroom more mature than GitLab for Education
- No significant advantage for this use case

**Slack Instead of Discord**: Rejected due to:
- Free tier 10k message limit (fills up mid-quarter)
- Education pricing still expensive for large classes
- Voice channels inferior to Discord

**Self-Hosted Cloud (OpenStack)**: Rejected as primary (acceptable as backup) due to:
- Setup and maintenance requires dedicated staff
- GPU virtualization complex (vGPU licenses expensive)
- Students prefer AWS experience on resume
- Good fallback if AWS credits run out

**Zoom for All Communication**: Rejected due to:
- Meeting fatigue (synchronous only)
- No persistent chat history
- Hard to track Q&A threads

### Implementation Notes

**Onboarding Checklist (Week 1)**:

**For All Students**:
- [ ] Access Canvas course site
- [ ] Join Discord server (verify with .edu email)
- [ ] Create GitHub account and join Classroom
- [ ] Complete safety training quiz
- [ ] Set up local development environment OR cloud workspace

**For Cloud-Based Students**:
- [ ] Apply for AWS Academy access (instructor adds to course)
- [ ] Launch first EC2 instance following guide
- [ ] Connect via SSH and VNC
- [ ] Verify Isaac Sim launches successfully

**For Local Workstation Students**:
- [ ] Verify Ubuntu 22.04 installed (dual-boot or native)
- [ ] Install NVIDIA drivers (510+)
- [ ] Install ROS 2 Humble
- [ ] Install Isaac Sim (Omniverse)
- [ ] Run verification script (provided)

**For Jetson Kit Owners**:
- [ ] Flash Jetson with provided image (JetPack 6.0)
- [ ] Connect RealSense and verify drivers
- [ ] Run test script (camera streams, IMU data)

**GitHub Classroom Workflow**:

1. **Instructor**: Create assignment template repository
   - Includes starter code, README, CI tests
   - Students fork automatically when they accept assignment

2. **Student**: Accepts assignment (gets personal fork)
   - Clones repository locally or to cloud workspace
   - Develops solution, commits regularly
   - Pushes to trigger CI (sees test results immediately)

3. **Submission**: Creates pull request to turn in
   - Automated tests run one final time
   - TA reviews code, leaves inline comments
   - Grade posted via rubric + PR merge

**Discord Server Structure**:

```
📚 COURSE INFO
├─ #syllabus (pinned messages, read-only)
├─ #announcements (instructor only)
└─ #general-chat

🤔 Q&A BY MODULE
├─ #module1-ros2
├─ #module2-simulation
├─ #module3-isaac
└─ #module4-vla

🛠️ TECHNICAL SUPPORT
├─ #linux-ubuntu-help
├─ #hardware-setup
├─ #gazebo-help
└─ #isaac-sim-help

🔬 LAB SESSIONS
├─ 🔊 TA Office Hours (voice channel)
├─ 🔊 Lab Session 1 (voice channel)
└─ 🔊 Lab Session 2 (voice channel)

🤝 COLLABORATION
├─ #project-teams
├─ #pair-programming
└─ #capstone-showcase
```

**Bot Integrations**:
- GitHub bot: Posts when CI fails (encourages students to check)
- Office hours bot: `/book-office-hours` command
- Anonymous feedback bot: `/submit-feedback` for course improvements

**AWS Cost Monitoring Dashboard**:
- Per-student spending tracked
- Alerts at 50%, 75%, 90% of budget
- Auto-email student and instructor
- Force-stop at 100% (prevent overages)

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Students don't check Discord (miss announcements) | Medium | Medium | Cross-post critical announcements to Canvas; Discord webhook to email digest |
| GitHub Classroom CI abused (cryptocurrency mining) | Low | High | Monitor for unusual compute usage; rate limit (5 runs per hour per student); GitHub detects and blocks miners |
| AWS credits run out mid-quarter | Medium | High | Track usage weekly; warn at 75%; fall back to university OpenStack cluster or local-only mode |
| Discord server becomes disorganized (spam, off-topic) | High | Low | Moderators (TAs) enforce channel topics; automated moderation bot for spam; archive old channels |
| Students uncomfortable with public GitHub profiles | Low | Medium | GitHub Classroom supports private repos; students can use anonymous usernames if privacy concerns |

**Sustainability Plan**:
- **Year 1**: Instructor sets up all infrastructure (40 hours setup time)
- **Year 2+**: TA can manage day-to-day (10 hours/quarter)
- **Long-term**: Migrate to institutionalized resources (IT manages cloud accounts, Canvas integration automated)

---

## Summary of Decisions

| Research Topic | Key Decision |
|---------------|--------------|
| R1: Pedagogy | Hybrid: Bloom's Taxonomy + Constructivism + Cognitive Apprenticeship + Flipped elements |
| R2: ROS 2 | Progressive abstraction: pub/sub → services/actions → full systems; Python-first |
| R3: Simulation | All three platforms: Gazebo (primary), Unity (vision), Isaac Sim (AI/advanced) |
| R4: Edge AI | Tiered hardware: Personal Jetson kits + Shared robots + Cloud alternative |
| R5: LLM | Provider-agnostic patterns; OpenAI default; local alternative; focus on integration not models |
| R6: Assessment | Multi-tier: Auto tests (40%) + Code review (20%) + Design doc (20%) + Demo (20%) |
| R7: Hardware | Economy kit ~$700 (Jetson Orin Nano Super + RealSense D435i + ReSpeaker); Cloud workstations |
| R8: Infrastructure | Canvas LMS + GitHub Classroom + AWS + Discord + YouTube; onboarding checklist critical |

---

## Next Steps

Phase 0 research complete. Ready to proceed to **Phase 1: Design & Contracts**.

**Phase 1 Deliverables**:
1. `data-model.md` - Formal course structure, assessment models, hardware configurations
2. `contracts/chapter-template.md` - Standard chapter structure
3. `contracts/lab-template.md` - Lab exercise format
4. `contracts/project-rubric.md` - Assessment rubric schema
5. `contracts/hardware-specs.yaml` - Detailed equipment specifications
6. `quickstart.md` - Instructor onboarding guide
7. Agent context update - Add course technology stack to Claude's working memory

**Approval Required**: Review research decisions with stakeholders before proceeding to detailed design phase.
