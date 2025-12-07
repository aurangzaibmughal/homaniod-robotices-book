# Data Model: Physical AI & Humanoid Robotics Course

**Feature**: 001-physical-ai-course
**Created**: 2025-12-07
**Purpose**: Define the structure of educational content and assessment artifacts

---

## Overview

This document defines the data models used throughout the Physical AI & Humanoid Robotics course. These models ensure consistency across all course materials, assessments, and infrastructure.

---

## Course Structure Model

### Course

```yaml
Course:
  id: "physical-ai-humanoid-robotics"
  title: "Physical AI & Humanoid Robotics"
  subtitle: "From Simulation to Embodied Intelligence"
  code: "CS499" # or institution-specific code
  credits: 4
  level: "Upper-division undergraduate / Graduate"

  duration:
    weeks: 13
    format: "Quarter"
    hours_per_week: "10-15"
    total_hours: "150-200"

  prerequisites:
    required:
      - "Python programming"
      - "Linear algebra"
      - "Calculus fundamentals"
    recommended:
      - "Machine learning basics"
      - "Linux familiarity"
      - "Control theory concepts"

  learning_outcomes:
    - id: "LO-001"
      description: "Design and implement ROS 2-based robotic systems"
      bloom_level: "Create"
    - id: "LO-002"
      description: "Develop perception pipelines using cameras, LiDAR, and IMUs"
      bloom_level: "Apply"
    # ... additional outcomes

  parts: [Part] # Array of Part objects
  assessments: [Assessment]
  resources: [Resource]
```

### Part

```yaml
Part:
  number: 1 # 1-7
  title: "Foundations of Physical AI"
  theme: "Understanding the Physical World"
  duration_weeks: 2

  objectives:
    - "Understand Physical AI principles"
    - "Learn sensor systems and perception"
    - "Master the Physical AI stack"

  chapters: [Chapter] # Array of Chapter objects
```

### Chapter

```yaml
Chapter:
  number: 1 # 1-26
  title: "Introduction to Physical AI"
  part_id: 1

  metadata:
    duration_hours: "3-4"
    difficulty: "Beginner" # Beginner | Intermediate | Advanced
    bloom_levels: ["Understand", "Apply"]

  learning_objectives:
    - id: "CH01-LO-001"
      text: "Define Physical AI and distinguish it from digital-only AI"
      bloom_level: "Understand"
    - id: "CH01-LO-002"
      text: "Explain the perception-cognition-action loop"
      bloom_level: "Understand"
    - id: "CH01-LO-003"
      text: "Analyze current state-of-the-art humanoid systems"
      bloom_level: "Analyze"

  content_sections:
    - section: "Introduction"
      subsections: []
    - section: "Key Concepts"
      subsections:
        - "What is Physical AI?"
        - "Embodied Intelligence"
        - "Perception-Cognition-Action Loop"
    - section: "Technical Deep Dive"
      subsections: []

  labs: [Lab]
  project: Project # Optional
  quiz: Quiz

  assets:
    figures_directory: "book/chapters/part-01-foundations/ch01-introduction-physical-ai/figures/"
    code_directory: "book/chapters/part-01-foundations/ch01-introduction-physical-ai/code/"
    videos: ["video-001", "video-002"]

  further_reading:
    papers: [Paper]
    resources: [Resource]
```

### Lab

```yaml
Lab:
  id: "lab-001"
  chapter_id: 1
  title: "Multi-sensor Data Collection and Visualization"

  metadata:
    duration_minutes: 120
    difficulty: "Beginner"
    type: "Guided" # Guided | Structured Challenge | Open Challenge

  objectives:
    - "Collect data from multiple sensors simultaneously"
    - "Visualize sensor streams in real-time"
    - "Implement basic sensor fusion"

  prerequisites:
    knowledge: ["Chapter 2 content", "Python basics"]
    software: ["ROS 2 Humble", "RViz2", "Python 3.10+"]
    hardware: [] # Optional
    prior_labs: []

  exercises:
    - exercise_number: 1
      title: "Setup ROS 2 Environment"
      type: "Guided"
      steps: []
      verification: "All nodes launch successfully"

    - exercise_number: 2
      title: "Implement Sensor Fusion"
      type: "Structured Challenge"
      requirements: []
      hints: []

  deliverables:
    - "Completed code files"
    - "Screenshots of working system"
    - "Brief write-up (2-3 paragraphs)"

  grading:
    rubric_id: "lab-rubric-standard"
    points: 10
    weight: 0.025 # 2.5% of course grade
```

### Project

```yaml
Project:
  id: "project-module-1"
  module: 1
  title: "Complete ROS 2 Package Development"
  type: "Individual" # Individual | Group

  duration_weeks: 2

  objectives:
    - "Design multi-node ROS 2 system"
    - "Implement sensor-processing-actuator pipeline"
    - "Create proper documentation and tests"

  requirements:
    functional:
      - id: "FR-001"
        description: "Sensor node publishes data at 10+ Hz"
        priority: "Must"
      - id: "FR-002"
        description: "Processing node transforms data correctly"
        priority: "Must"

    non_functional:
      - id: "NFR-001"
        description: "End-to-end latency < 100ms"
        metric: "latency"

  deliverables:
    - type: "code"
      description: "Complete ROS 2 workspace"
      format: "GitHub repository"

    - type: "documentation"
      description: "Design document with architecture diagram"
      format: "Markdown"

    - type: "demo"
      description: "Video or live demonstration"
      optional: false

  starter_code:
    repository: "github.com/course/project-1-starter"
    branch: "main"

  test_cases: [TestCase]

  rubric:
    rubric_id: "project-rubric-module-1"
    total_points: 100
    weight: 0.25 # 25% of course grade

  milestones:
    - week: 1
      deliverable: "Architecture design document"
      points: 20
    - week: 2
      deliverable: "Full implementation and demo"
      points: 80
```

---

## Assessment Model

### Assessment

```yaml
Assessment:
  id: "assessment-capstone"
  type: "Project" # Quiz | Lab | Project | Exam
  module: 4
  title: "Autonomous Humanoid with Conversational AI"

  weight: 0.25 # 25% of final grade
  points: 100

  due_date: "2025-03-15"
  late_policy:
    allowed: true
    penalty_per_day: 10 # percentage points
    max_days: 3

  rubric: Rubric
  submission_method: "GitHub Classroom"
```

### Rubric

```yaml
Rubric:
  id: "project-rubric-capstone"
  total_points: 100

  categories:
    - category: "Functionality"
      weight: 0.40
      points: 40
      description: "Does the implementation work as specified?"

      criteria:
        - criterion: "Core Requirements"
          levels:
            - level: "Exemplary"
              points_range: [36, 40]
              description: "All requirements met with robust error handling"
              indicators:
                - "Voice commands processed accurately"
                - "Robot executes planned actions successfully"
                - "Handles edge cases and errors gracefully"

            - level: "Proficient"
              points_range: [32, 35]
              description: "All core requirements met"
              indicators:
                - "Primary functionality works"
                - "Minor issues in edge cases"

            - level: "Developing"
              points_range: [24, 31]
              description: "Most requirements met"
              indicators:
                - "Core features work"
                - "Some gaps in functionality"

            - level: "Beginning"
              points_range: [0, 23]
              description: "Partial implementation"
              indicators:
                - "Significant gaps"
                - "Major features not working"

    # ... additional categories (Code Quality, Design, Testing, Documentation)

  bonus:
    category: "Hardware Demonstration"
    points: 10
    optional: true
    requirements:
      - "Simulation version works"
      - "Successfully deployed to physical robot"
```

### TestCase

```yaml
TestCase:
  id: "test-001"
  type: "Unit" # Unit | Integration | Simulation | Hardware
  description: "Sensor node publishes at required rate"

  input:
    setup: "Launch sensor node"
    parameters: {}

  expected_output:
    topic: "/sensor/data"
    rate_hz: 10
    message_type: "sensor_msgs/msg/Image"

  timeout_seconds: 5
  points: 5

  automated: true
  test_script: "tests/test_sensor_node.py"
```

### Quiz

```yaml
Quiz:
  id: "quiz-ch01"
  chapter_id: 1
  title: "Introduction to Physical AI - Knowledge Check"

  questions:
    - question_id: "q001"
      type: "Multiple Choice"
      text: "What is Physical AI?"
      options:
        - "AI that exists in physical hardware"
        - "AI systems that function in reality and comprehend physical laws"
        - "AI for physics simulations"
        - "AI running on embedded devices"
      correct_answer: 1 # Index
      explanation: "Physical AI refers to AI systems that understand and interact with the physical world..."
      points: 2

    - question_id: "q002"
      type: "Short Answer"
      text: "Describe the perception-cognition-action loop"
      rubric: "Must mention: sensors (perception), processing (cognition), actuators (action), feedback"
      points: 3
```

---

## Hardware Model

### WorkstationConfig

```yaml
WorkstationConfig:
  name: "Minimum Workstation"
  tier: "Minimum" # Minimum | Recommended | Premium

  specs:
    gpu:
      manufacturer: "NVIDIA"
      model: "RTX 4070 Ti"
      vram_gb: 12
      architecture: "Ada Lovelace"

    cpu:
      manufacturer: "AMD"
      model: "Ryzen 9 5900X"
      cores: 12
      threads: 24

    memory:
      capacity_gb: 64
      type: "DDR4"
      speed_mhz: 3200

    storage:
      primary:
        capacity_tb: 1
        type: "NVMe SSD"

    operating_system:
      distribution: "Ubuntu"
      version: "22.04 LTS"

  cost_usd: 2500

  use_cases:
    - "Run Isaac Sim basic scenes"
    - "Gazebo simulations"
    - "ROS 2 development"
```

### EdgeDeviceKit

```yaml
EdgeDeviceKit:
  name: "Economy Jetson Student Kit"
  total_cost_usd: 697

  components:
    - component_type: "Compute"
      name: "NVIDIA Jetson Orin Nano Super Dev Kit"
      model: "8GB"
      cost_usd: 249
      specs:
        ai_performance_tops: 40
        memory_gb: 8

    - component_type: "Camera"
      name: "Intel RealSense D435i"
      cost_usd: 349
      specs:
        rgb_resolution: "1920x1080"
        depth_resolution: "1280x720"
        has_imu: true

    - component_type: "Microphone"
      name: "ReSpeaker USB Mic Array v2.0"
      cost_usd: 69
      specs:
        microphones: 6
        far_field_range_m: 5

    - component_type: "Storage"
      name: "Samsung microSD 128GB"
      cost_usd: 30
      specs:
        capacity_gb: 128
        type: "UHS-I U3"

  purpose: "Edge AI deployment and inference learning"
  target_audience: "All students"
```

### RobotPlatform

```yaml
RobotPlatform:
  name: "Unitree Go2"
  type: "Quadruped"
  cost_usd: 2800

  specs:
    dimensions_mm: [705, 310, 400]
    weight_kg: 15
    max_speed_ms: 3.5
    battery_runtime_hours: 1
    payload_kg: 5

    onboard_compute: "NVIDIA Jetson"
    cameras: "3x RGB + depth"
    lidar: "Optional"

  software:
    ros_support: "Excellent"
    sdk: "Unitree SDK"
    simulation_models: ["URDF", "USD"]

  use_case: "Shared lab resource for 10-15 students"
  rationale: "Proxy robot teaching Physical AI concepts applicable to humanoids"
```

---

## Infrastructure Model

### LearningPlatform

```yaml
LearningPlatform:
  lms:
    platform: "Canvas" # or "Moodle"
    features:
      - "Syllabus hosting"
      - "Assignment submissions"
      - "Gradebook"
      - "Announcements"

  code_collaboration:
    platform: "GitHub Classroom"
    features:
      - "Starter code distribution"
      - "Automated testing (GitHub Actions)"
      - "Code review"
      - "Version control"

  cloud_compute:
    provider: "AWS Academy"
    instance_type: "g5.2xlarge"
    cost_per_hour_usd: 1.52
    student_budget_hours: 120
    quarter_cost_usd: 180

  communication:
    platform: "Discord"
    channels:
      - "#announcements"
      - "#q-and-a-module-1"
      - "#q-and-a-module-2"
      - "#lab-help"
      - "#project-teams"

  video_content:
    platform: "YouTube"
    playlist: "unlisted"
    content_types:
      - "Lecture recordings"
      - "Lab tutorials"
      - "Tool demonstrations"
```

### LabAccessSystem

```yaml
LabAccessSystem:
  booking_platform: "Google Calendar"

  time_slots:
    duration_minutes: 120
    slots_per_day: 6
    availability: "Mon-Fri 9am-9pm, Sat 10am-6pm"

  resources:
    - resource_type: "Robot"
      name: "Unitree Go2 #1"
      capacity: "2-3 students per slot"
      requires_training: true

    - resource_type: "Robot"
      name: "Unitree G1 Humanoid"
      capacity: "2-3 students per slot"
      requires_training: true

  safety_protocols:
    - "Safety briefing completion required"
    - "Buddy system (never operate alone)"
    - "E-stop procedures trained"
    - "Incident reporting form"
```

---

## Content Organization

### Directory Structure

```
book/
├── chapters/
│   ├── part-01-foundations/
│   │   ├── ch01-introduction-physical-ai/
│   │   │   ├── chapter.md
│   │   │   ├── figures/
│   │   │   ├── code/
│   │   │   ├── labs/
│   │   │   │   └── lab-01-multi-sensor-visualization.md
│   │   │   └── quiz.yaml
│   │   ├── ch02-sensor-systems/
│   │   └── ch03-physical-ai-stack/
│   ├── part-02-ros2-nervous-system/
│   │   └── ch04-ros2-fundamentals/
│   │       ├── chapter.md
│   │       ├── figures/
│   │       ├── code/
│   │       ├── labs/
│   │       │   ├── lab-04-hello-ros2.md
│   │       │   ├── lab-05-talker-listener.md
│   │       │   └── lab-06-custom-messages.md
│   │       └── quiz.yaml
│   └── ...
│
├── code-examples/
│   ├── ros2-packages/
│   │   └── perception_pipeline/
│   ├── simulation-worlds/
│   │   ├── gazebo/
│   │   ├── unity/
│   │   └── isaac/
│   └── ai-models/
│       ├── vision/
│       ├── language/
│       └── vla/
│
├── assessments/
│   ├── module-1-ros2/
│   │   ├── project-specification.md
│   │   ├── starter-code/
│   │   ├── test-suite/
│   │   └── rubric.yaml
│   └── capstone/
│
├── hardware/
│   ├── workstation-setup/
│   ├── edge-devices/
│   └── robot-platforms/
│
├── instructor-resources/
│   ├── syllabus.md
│   ├── lecture-slides/
│   ├── lab-solutions/
│   └── grading-scripts/
│
└── appendices/
    ├── installation-guides/
    ├── math-reference/
    ├── glossary.md
    └── resources.md
```

---

## Relationships and Dependencies

### Chapter Dependencies

```
Chapter 1 → Chapter 2 → Chapter 3
                ↓
        Chapter 4 → Chapter 5 → Chapter 6 → Chapter 7
                                        ↓
                        Chapter 8 → Chapter 9 → Chapter 10
                                        ↓
        Chapter 11 → Chapter 12 → Chapter 13 → Chapter 14
                                        ↓
        Chapter 15 → Chapter 16 → Chapter 17 → Chapter 18 → Chapter 19
                                                        ↓
                        Chapter 20 → Chapter 21 → Chapter 22
                                        ↓
                        Chapter 23 → Chapter 24/25 → Chapter 26
```

### Module Project Dependencies

```
Module 1 Project (ROS 2 Package)
    ↓
Module 2 Project (Gazebo Simulation) - builds on ROS 2 skills
    ↓
Module 3 Project (Isaac Perception) - builds on simulation + ROS 2
    ↓
Module 4 Capstone (VLA Integration) - integrates all previous modules
```

---

## Implementation Notes

### File Naming Conventions

**Chapters**: `chapter.md` (standard name in each chapter directory)
**Labs**: `lab-[number]-[slug].md` (e.g., `lab-01-multi-sensor-viz.md`)
**Figures**: `fig-[number]-[description].png` (e.g., `fig-01-pca-loop.png`)
**Code**: `[descriptive-name].py` (e.g., `sensor_node.py`)

### Metadata Standards

All chapter and lab files include YAML frontmatter:

```yaml
---
id: "ch01"
title: "Introduction to Physical AI"
part: 1
duration_hours: "3-4"
difficulty: "Beginner"
bloom_levels: ["Understand", "Apply"]
last_updated: "2025-12-07"
---
```

### Version Control

- Main branch: Published course materials
- Development branches: `chapter-[number]-dev`
- Student submissions: Individual forks via GitHub Classroom

---

*This data model ensures consistency, enables automation, and supports scalability as the course evolves.*
