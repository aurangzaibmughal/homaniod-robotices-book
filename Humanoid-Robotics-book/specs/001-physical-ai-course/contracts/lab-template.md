# Lab [X]: [Lab Title]

**Chapter**: [Chapter Number and Title]
**Duration**: [Estimated time, e.g., "90-120 minutes"]
**Difficulty**: [Beginner | Intermediate | Advanced]
**Type**: [Guided | Structured Challenge | Open Challenge]

---

## Lab Objectives

By completing this lab, you will:

1. [Specific, measurable objective]
2. [Specific, measurable objective]
3. [Specific, measurable objective]

**Learning Outcome**: [High-level skill or competency developed]

---

## Prerequisites

### Knowledge Prerequisites
- [ ] Completed Chapter [X]
- [ ] Understanding of [concept 1]
- [ ] Familiarity with [concept 2]

### Software Prerequisites
- [ ] [Software 1] installed (version X.X+)
- [ ] [Software 2] configured
- [ ] [Package/Library] available

**Installation Check**:
```bash
# Run these commands to verify prerequisites
command --version
another_command --check
```

**Expected Output**:
```
[What students should see if prerequisites are met]
```

### Hardware Prerequisites (if applicable)
- [ ] [Hardware component 1]
- [ ] [Hardware component 2]
- [ ] USB cable / power supply / etc.

### Prior Labs
- [ ] Lab [Y] - [Title] (if dependent)

---

## Setup Instructions

### Step 1: Environment Preparation

[Detailed instructions for setting up the lab environment]

```bash
# Commands to run
cd ~/workspace
mkdir lab_[X]_[name]
cd lab_[X]_[name]
```

### Step 2: Download Starter Code

**Option A: GitHub Classroom** (if using)
```bash
# Accept assignment at: [link]
git clone [repository-url]
cd [repository-name]
```

**Option B: Direct Download**
```bash
# Download from course repository
wget [url]/lab_[X]_starter.zip
unzip lab_[X]_starter.zip
```

### Step 3: Install Dependencies

```bash
# Install required packages
pip install -r requirements.txt
# or
rosdep install --from-paths src --ignore-src -r -y
```

### Step 4: Verify Setup

Run the verification script:

```bash
python verify_setup.py
# or
./check_environment.sh
```

**Expected Output**:
```
✓ All prerequisites met
✓ Environment configured correctly
✓ Ready to begin lab
```

**If verification fails**: See [Troubleshooting](#troubleshooting) section below.

---

## Lab Structure

This lab consists of [N] exercises with increasing difficulty:

1. **Exercise 1** (Guided): [Brief description] - ~[X] minutes
2. **Exercise 2** (Structured): [Brief description] - ~[X] minutes
3. **Exercise 3** (Challenge): [Brief description] - ~[X] minutes (optional)

---

## Exercise 1: [Name] (Guided)

### Goal

[Clear statement of what this exercise accomplishes]

### Background

[Brief context for why this exercise matters]

### Instructions

#### Step 1.1: [Action]

[Detailed explanation of what to do]

```python
# File: [filename.py]
# TODO: Implement this function

def function_name(param1, param2):
    """
    [Docstring explaining purpose]

    Args:
        param1: [description]
        param2: [description]

    Returns:
        [description]
    """
    # Your code here
    pass
```

**Hint**: [Helpful guidance without giving away the solution]

**Why this matters**: [Explanation of the concept being learned]

#### Step 1.2: [Next Action]

[Instructions]

```python
# Code example or template
```

#### Step 1.3: Test Your Implementation

Run the provided test:

```bash
python test_exercise1.py
```

**Expected Output**:
```
Test 1: PASS
Test 2: PASS
All tests passed!
```

### Checkpoint

**Verification Questions**:
- [ ] Does your code produce the expected output?
- [ ] Do all tests pass?
- [ ] Do you understand why each step was necessary?

**Demo**: [What students should be able to show/demonstrate]

---

## Exercise 2: [Name] (Structured Challenge)

### Goal

[What to accomplish]

### Requirements

You must implement a system that:

1. [Requirement 1 with acceptance criteria]
2. [Requirement 2 with acceptance criteria]
3. [Requirement 3 with acceptance criteria]

### Constraints

- Constraint 1: [e.g., "Must complete in under 100ms"]
- Constraint 2: [e.g., "Cannot use library X"]
- Constraint 3: [e.g., "Must handle edge case Y"]

### Starter Code

```python
# File: [filename.py]
# Framework provided - implement the TODOs

class YourClass:
    def __init__(self):
        # TODO: Initialize your data structures
        pass

    def method1(self, param):
        # TODO: Implement this method
        pass

    def method2(self, param):
        # TODO: Implement this method
        pass
```

### Hints

<details>
<summary>Hint 1: [Topic]</summary>

[Helpful guidance]

</details>

<details>
<summary>Hint 2: [Topic]</summary>

[More specific guidance]

</details>

<details>
<summary>Hint 3: Algorithm Suggestion</summary>

Consider using [algorithm/approach]. The steps would be:
1. [Step 1]
2. [Step 2]
3. [Step 3]

</details>

### Testing

```bash
# Run the test suite
python test_exercise2.py

# Run with verbose output
python test_exercise2.py -v

# Run specific test
python test_exercise2.py TestClass.test_specific_case
```

### Validation Criteria

Your solution must:
- [ ] Pass all provided test cases
- [ ] Handle edge cases (empty input, null values, etc.)
- [ ] Meet performance requirements
- [ ] Follow code style guidelines (PEP 8)

---

## Exercise 3: [Name] (Open Challenge - Optional)

### Goal

[Open-ended goal with room for creativity]

### Challenge Description

[Detailed description of the problem to solve]

**Scenario**: [Real-world context]

### Requirements

**Minimum Viable Solution**:
- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

**Bonus Features** (for advanced students):
- [ ] Bonus feature 1 (+10 points)
- [ ] Bonus feature 2 (+10 points)
- [ ] Bonus feature 3 (+5 points)

### Evaluation Criteria

Your solution will be evaluated on:

1. **Functionality** (40%): Does it work as specified?
2. **Code Quality** (20%): Is it well-structured and documented?
3. **Design** (20%): Are architectural choices appropriate?
4. **Innovation** (20%): Creative solutions beyond the basics?

### Starting Point

You're on your own for this one! Start from scratch or build on Exercise 2.

**Resources that might help**:
- [Link to relevant documentation]
- [Link to example project]
- [Link to research paper]

---

## Submission

### What to Submit

1. **Code Files**:
   - [ ] All `.py` files with your implementation
   - [ ] Any configuration files modified
   - [ ] README.md explaining your approach

2. **Documentation**:
   - [ ] Brief write-up (300-500 words) describing:
     - Your implementation approach
     - Challenges encountered and how you solved them
     - What you learned
     - (For Exercise 3) Design decisions and trade-offs

3. **Verification**:
   - [ ] Screenshot or recording showing your solution working
   - [ ] Test output showing all tests passing

### Submission Methods

**GitHub Classroom**:
```bash
git add .
git commit -m "Complete Lab [X]: [Title]"
git push origin main
```

**LMS Upload**:
- Zip your project directory
- Upload to Canvas/Moodle assignment
- Name format: `lab[X]_[your_name].zip`

### Deadline

**Due**: [Date and time]

**Late Policy**: [Late submission policy]

---

## Troubleshooting

### Common Issues

#### Issue: [Common error message or problem]

**Symptoms**:
- [What student sees]
- [Error message]

**Causes**:
- [Root cause 1]
- [Root cause 2]

**Solution**:
```bash
# Commands to fix
fix_command_here
```

**Verification**:
```bash
# Verify it's fixed
check_command
```

#### Issue: [Another common problem]

[Similar structure]

### Getting Help

**Self-Help Resources**:
1. Review the [Chapter X notes]
2. Check the [debugging guide]
3. Read [tool documentation]

**Peer Help**:
- Post in Discord #lab-help channel
- Include: error message, what you tried, relevant code snippet

**TA/Instructor Help**:
- Office hours: [Schedule]
- Email: [Contact]

**When asking for help, include**:
1. What you're trying to accomplish
2. What you've tried
3. Error messages (full text)
4. Relevant code snippet (not your entire project)

---

## Learning Check

After completing this lab, you should be able to answer:

1. **Conceptual**: [Question testing understanding of concepts]
2. **Practical**: [Question testing ability to apply skills]
3. **Analytical**: [Question testing deeper reasoning]

<details>
<summary>Self-Assessment Answers</summary>

1. [Answer to question 1]
2. [Answer to question 2]
3. [Answer to question 3]

</details>

---

## Extension Activities (Optional)

For students who finish early or want extra practice:

### Extension 1: [Activity Name]

[Description of additional challenge]

**Learning Goal**: [What additional skill this develops]

### Extension 2: [Activity Name]

[Description]

### Extension 3: Research Task

Investigate [topic] and write a 1-page summary:
- How it relates to this lab
- Current state-of-the-art
- Potential applications

---

## Grading Rubric (If Graded)

| Category | Excellent (100%) | Proficient (85%) | Developing (70%) | Beginning (50%) |
|----------|------------------|------------------|------------------|-----------------|
| **Functionality** | All requirements met, handles edge cases | All core requirements met, minor edge case issues | Most requirements met, some gaps | Partial implementation |
| **Code Quality** | Clean, well-documented, follows best practices | Clear structure, adequate docs | Inconsistent style, minimal docs | Poor structure, undocumented |
| **Testing** | All tests pass, additional tests added | All provided tests pass | Most tests pass | Many test failures |
| **Documentation** | Thorough write-up, clear explanations | Adequate explanation of approach | Brief description, missing details | Incomplete or missing |

**Total Points**: 100

**Breakdown**:
- Exercise 1: 30 points
- Exercise 2: 40 points
- Exercise 3: 20 points (bonus)
- Documentation: 10 points

---

## Connection to Course

**Previous Labs**: This builds on [Lab Y] where you learned [concept].

**Next Labs**: The skills from this lab will be used in [Lab Z] for [purpose].

**Course Project**: This lab is preparation for [module project / capstone] component [X].

---

## Instructor Notes

**Teaching Tips**:
- Common misconceptions: [List]
- Good discussion questions: [List]
- Time management: [Suggestions for pacing]

**Solutions**: See `instructor-resources/lab-[X]-solutions/` directory.

**Grading Notes**: [Specific things to look for when grading]

---

*Lab designed following Cognitive Apprenticeship model: Modeling → Coaching → Scaffolding → Fading*
