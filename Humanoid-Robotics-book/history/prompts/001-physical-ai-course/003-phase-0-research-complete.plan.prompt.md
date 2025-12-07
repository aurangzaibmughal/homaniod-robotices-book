---
id: 003
title: Phase 0 Research Complete
stage: plan
date: 2025-12-07
surface: agent
model: claude-sonnet-4.5
feature: 001-physical-ai-course
branch: 001-physical-ai-course
user: aurangzaib
command: /sp.plan (Phase 0 execution)
labels: ["research", "pedagogical-design", "hardware-optimization", "infrastructure-planning"]
links:
  spec: specs/001-physical-ai-course/spec.md
  plan: specs/001-physical-ai-course/plan.md
  research: specs/001-physical-ai-course/research.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/001-physical-ai-course/research.md
  - history/prompts/001-physical-ai-course/003-phase-0-research-complete.plan.prompt.md
tests:
  - All 8 research topics investigated and documented
---

## Prompt

yes

(User confirmed proceeding with Phase 0 research execution)

## Response snapshot

Completed Phase 0 research by investigating 8 critical architecture decisions for Physical AI & Humanoid Robotics Course and documenting comprehensive findings in research.md.

**Research Document**: 18,000+ word comprehensive investigation covering pedagogical frameworks, technical platforms, hardware optimization, assessment design, and infrastructure planning.

**R1: Pedagogical Frameworks for Hands-On Technical Education**
- **Decision**: Hybrid framework combining Bloom's Taxonomy + Constructivism + Cognitive Apprenticeship + Flipped classroom elements
- **Rationale**: Provides clear learning progression (Remember → Create), active knowledge construction through labs, expert modeling with scaffolding, efficient use of lab time
- **Implementation**: Chapter structure with 30-40% theory, 40-50% technical deep dive, 10-15% hands-on labs
- **Risks Mitigated**: Cognitive overload (one platform per module), unprepared students (concept quizzes), theory-practice gap (video demonstrations)

**R2: ROS 2 Education Best Practices**
- **Decision**: Progressive abstraction approach, Python-first (rclpy exclusively, no C++)
- **Rationale**: ROS 2 complex architecture introduced incrementally; Python reduces cognitive load; industry uses Python for prototyping
- **Implementation**: Week 3 (pub/sub) → Week 4 (services/actions) → Week 5 (launch files, URDF)
- **Key Teaching**: Minimal viable examples → complexify; heavy RViz2 visualization; debugging tools taught early

**R3: Simulation Platform Trade-offs**
- **Decision**: Use all three platforms with role differentiation - Gazebo (primary), Unity (vision), Isaac Sim (AI)
- **Rationale**: Each excels in different areas; teaches trade-offs; mirrors real-world multi-tool workflows
- **Platform Selection Matrix**: Physics fundamentals → Gazebo; Vision training → Unity/Isaac; Synthetic data at scale → Isaac; Multi-robot systems → Gazebo
- **Asset Portability**: Maintain URDF source, export to SDF and USD; conversion scripts provided

**R4: Edge AI Deployment Pedagogy**
- **Decision**: Tiered hardware access - Personal Jetson kits (all students) + Shared robots (2-3 units) + Cloud alternative
- **Rationale**: Edge deployment core objective; $600 Jetson kit within budget; shared expensive robots realistic; 90% development in simulation
- **Sim-to-Real Workflow**: Design in sim → Validate with synthetic data → Deploy to Jetson (desk test) → Deploy to robot (lab session) → Iterate
- **Lab Management**: 2-hour time slots, mandatory safety training, buddy system, geo-fencing

**R5: LLM Integration for Robotics**
- **Decision**: Provider-agnostic API approach; OpenAI default (GPT-4 + Whisper); local alternative (Ollama); focus on patterns not models
- **Rationale**: Rapid model evolution requires teaching principles not specifics; OpenAI most accessible; local models for cost/privacy control
- **Abstraction Layer**: LLMPlanner interface with OpenAIPlanner, OllamaPlanner, MockPlanner implementations
- **Future-Proofing**: Teach prompt engineering, tool use, error handling, evaluation metrics (transcend specific models)

**R6: Assessment and Rubric Design**
- **Decision**: Multi-tier strategy - Automated tests 40% + Code quality 20% + Design doc 20% + Live demo 20%; hardware demo +10% bonus
- **Rationale**: Simulation grading eliminates hardware variability; code quality teaches professionalism; design doc reveals understanding; demo optional for fairness
- **Rubric Structure**: 4 levels (Exemplary/Proficient/Developing/Beginning) per category with specific descriptors
- **Automation**: GitHub Actions CI runs tests immediately; TAs focus on code review and design evaluation

**R7: Hardware Cost Optimization**
- **Decision**: Economy Jetson Student Kit $697 total - Orin Nano Super ($249) + RealSense D435i ($349) + ReSpeaker ($69) + microSD ($30)
- **Rationale**: New Orin Nano Super (2024) drops price 50% while increasing performance; 40 TOPS sufficient for Isaac ROS; 8GB RAM minimum viable
- **Workstation Solution**: Cloud-based (AWS g5.2xlarge) $180/quarter instead of $3k local RTX machine
- **No Robot in Basic Kit**: Robots too expensive ($3k-$16k); shared lab model + focus on "brains without bodies"

**R8: Course Delivery Infrastructure**
- **Decision**: Multi-layer - Canvas LMS + GitHub Classroom + AWS Academy + Discord + YouTube
- **Rationale**: Canvas for official integration; GitHub for industry workflow + CI/CD; AWS for accessible compute; Discord superior to Slack/email; YouTube unlimited free hosting
- **Onboarding Critical**: Week 1 checklist ensures all students have access to all platforms before content begins
- **Cost Monitoring**: Per-student AWS budget tracking with alerts at 50%/75%/90%; auto-shutdown prevents overages

## Outcome

- ✅ Impact: Phase 0 research complete with comprehensive investigation of 8 critical architecture decisions. Each topic includes decision made, detailed rationale, alternatives considered, implementation notes, and risk mitigation strategies. Research provides evidence-based foundation for Phase 1 detailed design. Total document: 18,000+ words covering pedagogy, technical platforms, hardware economics, assessment philosophy, and infrastructure.
- 🧪 Tests: All 8 research questions answered with actionable decisions. Each decision validated against constraints (13-week timeline, $700 hardware budget, 20-30 student cohorts, mixed hardware access).
- 📁 Files: Created 1 file (research.md with 8 comprehensive research investigations) and this PHR documenting research completion
- 🔁 Next prompts: Phase 1 Design & Contracts - Create data-model.md (course structure schemas), contracts/ directory (chapter/lab/rubric templates), quickstart.md (instructor guide), and update agent context. Alternatively, proceed to /sp.tasks for implementation task breakdown.
- 🧠 Reflection: Research phase successfully bridges specification (WHAT to build) and design (HOW to build it). Decisions balance educational best practices with practical constraints. Hardware cost optimization achieves $700 target while maintaining learning quality. Multi-tier assessment strategy addresses hardware variability fairly. Infrastructure choices leverage institutional standards (Canvas) while adopting industry tools (GitHub, AWS, Discord).

## Evaluation notes (flywheel)

- Failure modes observed: None. Research phase completed successfully with all 8 topics comprehensively investigated.
- Graders run and results (PASS/FAIL): Research Completeness Check - PASS (all 8 topics include decision, rationale, alternatives, implementation notes, risks/mitigations)
- Prompt variant (if applicable): N/A - First research phase for this feature
- Next experiment (smallest change to try): Execute Phase 1 design to create formal data models and contract specifications. Priority: data-model.md defines course structure hierarchy enabling contract template creation. Consider whether to continue with Phase 1 or pivot to task breakdown (/sp.tasks) if stakeholder wants to start implementation sooner.
