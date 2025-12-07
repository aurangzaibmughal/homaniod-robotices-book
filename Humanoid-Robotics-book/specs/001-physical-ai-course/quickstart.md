# Quickstart Guide: Physical AI & Humanoid Robotics Course
## Instructor Onboarding

**Version**: 1.0
**Last Updated**: 2025-12-07
**Estimated Setup Time**: 20-30 hours over 4-6 weeks

---

## Overview

This guide helps instructors set up and deliver the Physical AI & Humanoid Robotics course. Follow these steps sequentially for a smooth launch.

**Timeline Recommendation**: Start setup 6-8 weeks before course begins.

---

## Phase 1: Pre-Course Planning (6-8 weeks before start)

### Week -8 to -6: Strategic Planning

#### 1.1 Review Course Materials

- [ ] Read [BOOK_CONSTITUTION.md](../../BOOK_CONSTITUTION.md) for educational philosophy
- [ ] Review [spec.md](./spec.md) for course overview and learning outcomes
- [ ] Read [plan.md](./plan.md) for technical architecture
- [ ] Study [research.md](./research.md) for pedagogical decisions

**Time**: 6-8 hours

#### 1.2 Determine Hardware Model

**Decision**: How will students access hardware?

**Option A: Student Purchase** (Recommended for most institutions)
- Students buy Jetson kit (~$700) and keep after course
- **Pros**: Students own equipment, flexible access
- **Cons**: Upfront cost barrier for some students
- **Action**: Create purchase guide for students

**Option B: Institutional Loan Program**
- University buys 30 kits, students borrow
- **Pros**: Lower student cost (~$150 deposit)
- **Cons**: Logistics, breakage tracking
- **Action**: Set up check-out/check-in system

**Option C: Hybrid** (Recommended if budget allows)
- 20 students purchase, 10-kit loan pool for financial hardship
- **Pros**: Balance accessibility and flexibility
- **Cons**: More complex administration

**Resources**: See [contracts/hardware-specs.yaml](./contracts/hardware-specs.yaml)

**Time**: 2-3 hours planning + approval process

#### 1.3 Budget and Procurement

**Required Institutional Investments**:

```
Shared Lab Robots:
- 2x Unitree Go2 Quadruped: $5,600
- 1x Unitree G1 Humanoid: $16,000
- Lab equipment (arena, calibration): $2,800

Optional (if loan program):
- 10x Jetson kits: $7,000

Cloud Credits:
- AWS Academy application (free credits for students)
- OR institutional AWS account ($180/student/quarter)

Total: $24,400 minimum (+ $7,000 if loan program)
```

**Actions**:
- [ ] Submit budget request to department
- [ ] Get procurement approvals
- [ ] Apply for AWS Academy institutional membership

**Time**: 4-6 hours + approval wait time

---

## Phase 2: Infrastructure Setup (4-6 weeks before start)

### Week -6 to -5: Platform Configuration

#### 2.1 Set Up GitHub Organization

**Steps**:
1. Create GitHub Organization for the course
   - Name: `[Institution]-Physical-AI-2025` or similar

2. Set up GitHub Classroom
   - Visit: https://classroom.github.com/
   - Connect to organization
   - Create first assignment (placeholder)

3. Create course repositories:
   ```
   course-materials/          # Main course repo
   project-1-starter/         # Module 1 starter code
   project-2-starter/         # Module 2 starter code
   project-3-starter/         # Module 3 starter code
   capstone-starter/          # Capstone starter code
   ```

4. Set up CI/CD templates
   - Copy `.github/workflows/` templates from course materials
   - Configure GitHub Actions for automated testing

**Resources**: GitHub Education benefits at https://education.github.com/

**Time**: 3-4 hours

#### 2.2 Configure AWS Academy

**Steps**:
1. Complete AWS Academy institutional application
   - Visit: https://aws.amazon.com/education/awsacademy/
   - Processing time: 2-4 weeks

2. Once approved, create Learner Lab
   - Instance type: g5.2xlarge
   - Student budget: 120 hours ($180 value)
   - Auto-shutdown: 2 hours idle

3. Create custom AMI with pre-installed software:
   ```bash
   # Launch g5.2xlarge instance
   # Install: Ubuntu 22.04, ROS 2 Humble, Gazebo, Isaac Sim
   # Create AMI snapshot
   # Share AMI ID with students
   ```

**Alternative**: If AWS Academy unavailable, use:
- Azure for Students
- GCP Education
- On-premise GPU cluster (if available)

**Time**: 6-8 hours + AWS approval wait

#### 2.3 Set Up Communication Platforms

**Discord Server**:
1. Create server: "Physical AI & Humanoid Robotics"
2. Create channels:
   ```
   📚 COURSE INFO
   ├─ #syllabus (read-only)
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
   ├─ 🔊 TA Office Hours (voice)
   ├─ 🔊 Lab Session 1 (voice)
   └─ 🔊 Lab Session 2 (voice)
   ```

3. Set up moderation:
   - Add TAs as moderators
   - Configure auto-moderation bot (MEE6 or similar)

4. Create invite link (set to expire after first week of class)

**Time**: 1-2 hours

**Canvas/Moodle LMS**:
1. Create course site
2. Upload syllabus
3. Create assignment placeholders
4. Set up gradebook structure
5. Configure integrations (GitHub, Discord if available)

**Time**: 2-3 hours

**YouTube Channel**:
1. Create unlisted playlist: "Physical AI Course 2025"
2. Upload placeholder video explaining channel use
3. Prepare QR codes for linking from book chapters

**Time**: 1 hour

---

### Week -5 to -4: Hardware Setup

#### 2.4 Order and Configure Hardware

**Robot Platforms**:
- [ ] Order 2x Unitree Go2 (lead time: 4-8 weeks)
- [ ] Order 1x Unitree G1 (lead time: 8-12 weeks)
- [ ] Set up robot testing arena
- [ ] Complete safety training certification

**Jetson Kits** (if institutional purchase):
- [ ] Order 10-30 kits depending on model
- [ ] Flash with course image (JetPack 6.0)
- [ ] Test each kit with verification script
- [ ] Label and inventory

**Workstations** (if providing lab machines):
- [ ] Order/configure 10-15 RTX workstations
- [ ] Install Ubuntu 22.04 LTS
- [ ] Install software stack (see Section 2.6)

**Time**: 4-6 hours setup + procurement lead time

#### 2.5 Lab Space Preparation

**Physical Setup**:
- [ ] Designate robot operation area (2m x 3m minimum)
- [ ] Install safety barriers/fencing
- [ ] Set up charging stations
- [ ] Install overhead camera for recording demos
- [ ] Create tool storage area
- [ ] Post safety protocols prominently

**Booking System**:
- [ ] Create Google Calendar: "Physical AI Lab - Robot Bookings"
- [ ] Set up 2-hour time slots
- [ ] Share calendar with enrolled students
- [ ] Create booking guidelines document

**Time**: 4-6 hours

#### 2.6 Software Installation (Workstations)

**Standard Software Stack**:

```bash
# Ubuntu 22.04 LTS
# 1. Update system
sudo apt update && sudo apt upgrade -y

# 2. Install NVIDIA drivers (version 535+)
sudo apt install nvidia-driver-535
sudo reboot

# 3. Install ROS 2 Humble
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
sudo apt install ros-humble-desktop python3-colcon-common-extensions -y

# 4. Install Gazebo Harmonic
sudo apt install gz-harmonic -y

# 5. Install Isaac Sim (requires Omniverse)
# Download from: https://developer.nvidia.com/isaac-sim
# Follow installation wizard

# 6. Install development tools
sudo apt install python3-pip git vim build-essential -y
pip3 install pytest numpy opencv-python matplotlib

# 7. Install RealSense SDK (for camera support)
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE
sudo add-apt-repository "deb https://librealsense.intel.com/Debian/apt-repo $(lsb_release -cs) main" -u
sudo apt install librealsense2-dkms librealsense2-utils -y
```

**Verification Script**:
```bash
# Create verify_install.sh
./verify_install.sh
# Should output: ✓ All components installed correctly
```

**Time**: 2-3 hours per workstation

---

## Phase 3: Content Preparation (3-4 weeks before start)

### Week -4 to -3: Course Materials

#### 3.1 Prepare Week 1-2 Materials

**Priority**: Have first 2 weeks ready before course starts

- [ ] Finalize syllabus
- [ ] Record/prepare Week 1 lecture (Introduction to Physical AI)
- [ ] Record/prepare Week 2 lecture (Sensor Systems)
- [ ] Test Lab 1 (Multi-sensor Visualization)
- [ ] Prepare student onboarding checklist
- [ ] Create hardware setup guides

**Time**: 12-16 hours

#### 3.2 Create Student Onboarding Pack

**Contents**:
1. **Welcome Email Template**
   - Course overview
   - Hardware requirements
   - Pre-course checklist
   - Discord invite link

2. **Setup Guides**:
   - Ubuntu 22.04 installation (dual-boot or native)
   - ROS 2 Humble installation
   - GitHub account setup
   - AWS Academy access (if using)
   - Jetson kit setup (if applicable)

3. **Verification Scripts**:
   - `check_prerequisites.sh` - Verifies software installation
   - `test_ros2.sh` - Tests ROS 2 workspace
   - `test_jetson.sh` - Tests Jetson hardware

**Time**: 4-6 hours

#### 3.3 Prepare Assessment Materials

**Module 1 (ROS 2) Project**:
- [ ] Finalize project specification
- [ ] Create starter code repository
- [ ] Write automated test suite
- [ ] Test solution implementation
- [ ] Create grading rubric
- [ ] Prepare TA grading guide

**Repeat for Modules 2-4** (can be done during quarter)

**Time**: 8-10 hours per module

---

## Phase 4: Pre-Launch Testing (1-2 weeks before start)

### Week -2 to -1: Final Preparations

#### 4.1 Conduct Dry Run

**Test with TAs or pilot students**:
- [ ] Complete Week 1 setup (student perspective)
- [ ] Run through Lab 1
- [ ] Test submission workflow (GitHub Classroom)
- [ ] Test robot booking system
- [ ] Verify all links in course materials work
- [ ] Check video playback on various devices

**Time**: 4-6 hours

#### 4.2 TA Training

**Topics to cover**:
1. Course philosophy and learning objectives
2. GitHub Classroom workflow
3. Grading rubrics and standards
4. Discord moderation
5. Lab safety protocols
6. Robot operation training
7. Common troubleshooting scenarios

**Materials**:
- TA handbook (create from course materials)
- Grading examples
- FAQs document

**Time**: 4-6 hour training session

#### 4.3 Final Checklist

- [ ] All Week 1-2 materials uploaded
- [ ] Discord server ready and tested
- [ ] GitHub Classroom assignments created
- [ ] LMS gradebook configured
- [ ] AWS/cloud access verified
- [ ] Robot lab operational
- [ ] TAs trained
- [ ] Student welcome emails ready

---

## Phase 5: Course Launch (Week 1)

### First Week Activities

#### Day 1: Course Introduction
- [ ] Deliver welcome lecture
- [ ] Share syllabus and course policies
- [ ] Distribute hardware purchase/loan information
- [ ] Send Discord invite
- [ ] Assign pre-work: Environment setup

#### Day 2-3: Technical Onboarding
- [ ] Host setup workshop (Ubuntu, ROS 2, GitHub)
- [ ] TAs available for troubleshooting
- [ ] Students run verification scripts
- [ ] Address common installation issues

#### Day 4-5: First Lab Session
- [ ] Lab 1: Multi-sensor Data Visualization
- [ ] Monitor Discord for questions
- [ ] Document common issues for FAQ

---

## Ongoing Operations

### Weekly Instructor Tasks

**Before Each Week**:
- [ ] Review and finalize lecture materials
- [ ] Test lab exercises
- [ ] Upload materials to LMS
- [ ] Post announcement in Discord
- [ ] Prepare any new code examples

**During Week**:
- [ ] Deliver lectures
- [ ] Hold office hours
- [ ] Monitor Discord Q&A
- [ ] Respond to student questions
- [ ] Oversee lab sessions

**After Week**:
- [ ] Grade submissions (with TAs)
- [ ] Provide feedback
- [ ] Update FAQ based on common questions
- [ ] Adjust next week's materials if needed

**Time**: 10-15 hours per week

### TA Responsibilities

- Grade labs and projects (5-10 hours/week)
- Hold office hours (2-4 hours/week)
- Monitor Discord (1-2 hours/day)
- Assist in lab sessions (4-6 hours/week)
- Manage robot bookings
- Hardware troubleshooting

**Recommended**: 2 TAs for class of 30 students

---

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue: Students can't install ROS 2 on Windows/Mac

**Solution**:
- Primary: Dual-boot Ubuntu 22.04 (provide guide)
- Alternative: AWS cloud workstation
- Not recommended: WSL2 (compatibility issues)

#### Issue: Isaac Sim won't launch (insufficient GPU)

**Solution**:
- Check NVIDIA drivers (535+)
- Verify RTX GPU (non-RTX won't work)
- Alternative: Use cloud instance
- Fallback: Focus on Gazebo, skip Isaac modules

#### Issue: Jetson kit not working

**Solution**:
- Reflash with course image
- Check power supply (5V/4A required)
- Test RealSense separately
- Use loan kit while debugging

#### Issue: Too many robot booking conflicts

**Solution**:
- Extend lab hours (evenings, weekends)
- Increase slot capacity (3→4 students per slot)
- Prioritize capstone students
- Simulation-only alternative for early modules

---

## Resources and Support

### Documentation
- Full course materials: `book/` directory
- Contracts and templates: `specs/001-physical-ai-course/contracts/`
- Hardware specs: `contracts/hardware-specs.yaml`
- Research decisions: `research.md`

### Community
- Instructor Discord: [link to instructor channel]
- Course GitHub: [link to organization]
- Email: [instructor email]

### Vendor Support
- NVIDIA Developer Forums (Isaac Sim)
- ROS 2 Discourse
- Unitree support (robots)
- Intel RealSense support

---

## Post-Quarter Actions

### Course Evaluation
- [ ] Collect student feedback
- [ ] Review assessment data
- [ ] Identify areas for improvement
- [ ] Update materials based on feedback

### Hardware Maintenance
- [ ] Inspect robots for damage
- [ ] Service/repair as needed
- [ ] Update firmware
- [ ] Recharge all batteries
- [ ] Clean and organize lab

### Content Updates
- [ ] Fix identified errors
- [ ] Update for new tool versions
- [ ] Add new examples based on student projects
- [ ] Document lessons learned

---

## Estimated Time Investment

**One-Time Setup** (First offering):
- Pre-course planning: 10-15 hours
- Infrastructure setup: 20-30 hours
- Content preparation: 40-60 hours (first 2 weeks; rest during quarter)
- **Total**: 70-105 hours

**Ongoing** (Per quarter):
- Weekly preparation: 10-15 hours/week × 13 weeks = 130-195 hours
- Grading: 4-6 hours/week × 13 weeks = 52-78 hours
- Office hours: 2 hours/week × 13 weeks = 26 hours
- **Total**: 208-299 hours

**Subsequent Offerings**:
- Significantly reduced (materials exist, infrastructure set up)
- Estimated: 150-200 hours per quarter

---

## Success Metrics

**Target Outcomes**:
- ✅ 80%+ students complete all 4 module projects
- ✅ 90%+ students successfully deploy to Jetson
- ✅ Capstone success rate >75%
- ✅ Course evaluation >4.0/5.0
- ✅ Students produce portfolio-ready projects

---

## Next Steps

After completing this quickstart:
1. Review [BOOK_CONSTITUTION.md](../../BOOK_CONSTITUTION.md) for detailed course structure
2. Study first 2 chapters to prepare initial lectures
3. Join instructor community (Discord/email list)
4. Begin infrastructure setup checklist

**Questions?** Contact [course coordinator email]

---

*This guide evolves based on instructor feedback. Please contribute improvements!*
