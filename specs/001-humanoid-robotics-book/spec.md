# Feature Specification: Humanoid Robotics Book

**Feature Branch**: `001-humanoid-robotics-book`
**Created**: 2025-12-05
**Status**: Draft
**Input**: User description: "ust-Win Goals (Success = All 5)

Student can go from zero → voice-controlled humanoid (sim or real) in 13 weeks.
Total learner cost ≤ $750 (hardware + cloud).
Book goes viral: shared by Zia/Rehan/Junaid/Wania on X as Panaversity’s flagship.
Urdu version live + used by 500+ Pakistani learners in first quarter.
Live, zero-cost, forever on GitHub Pages + free tiers by Nov 30, 2025 6 PM.

Hard Constraints

$0 out-of-pocket (only free tiers)
Fully open-source (CC-BY-SA-4.0 + Apache-2.0)
Repo ≤ 500 MB
Works on 20 Mbps Pakistani internet
No paid NVIDIA licenses, no paid hosting ever

Out of Scope (v1)

LMS, certificates, cohorts
Real robots included
Languages beyond English + Urdu
Custom foundation models"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Zero to Voice-Controlled Humanoid (Priority: P1)

A student, with no prior experience, can follow the book to build or simulate a voice-controlled humanoid robot within 13 weeks.

**Why this priority**: This is the core learning outcome and the primary value proposition of the book.

**Independent Test**: A new student can follow the book's instructions, code examples, and guidance to successfully complete the project, resulting in a functional voice-controlled humanoid (simulated or real).

**Acceptance Scenarios**:

1. **Given** a student with no prior robotics/programming experience, **When** they follow the book for 13 weeks, **Then** they will have a working voice-controlled humanoid.
2. **Given** the provided hardware and cloud budget ($750), **When** a student acquires necessary components, **Then** the total cost will not exceed $750.

---

### User Story 2 - Urdu Language Support & Accessibility (Priority: P1)

The book is available in Urdu and is accessible to Pakistani learners, resulting in significant adoption.

**Why this priority**: This is a key goal for viral spread and targeting a specific learner demographic.

**Independent Test**: Urdu-speaking learners can read, understand, and use the Urdu version of the book. The book achieves 500+ Pakistani learners in the first quarter.

**Acceptance Scenarios**:

1. **Given** a Pakistani learner with 20 Mbps internet, **When** they access the Urdu version, **Then** the book will load and function correctly.
2. **Given** the book's content, **When** it's shared by influencers (Zia, Rehan, Junaid, Wania) on X, **Then** it will significantly increase visibility and adoption.

---

### User Story 3 - Zero-Cost, Open-Source, and Reproducible (Priority: P1)

The book is freely accessible, open-source, and can be instantly reproduced by any learner.

**Why this priority**: This is fundamental to the book's mission and viral potential.

**Independent Test**: Any learner with Node.js ≥ 20 can fork the repository and have an identical running book locally in ≤ 3 minutes. The book is hosted on GitHub Pages for free forever.

**Acceptance Scenarios**:

1. **Given** a learner with Node.js ≥ 20, **When** they fork the repository and follow local setup instructions, **Then** a functional book will be running in ≤ 3 minutes.
2. **Given** the deployment to GitHub Pages, **When** the book is accessed, **Then** it will be live and zero-cost forever.

---

### Edge Cases

- What happens if a student does not have 20 Mbps internet? The book should still load, but content requiring higher bandwidth (e.g., video, large 3D models) might be slower.
- How does the system handle students exceeding the $750 hardware/cloud budget? The book should guide students to stay within the budget, and alternative (cheaper) options should be provided where possible.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The book MUST provide clear, step-by-step instructions for building/simulating a voice-controlled humanoid.
- **FR-002**: The book MUST include all necessary code examples and configurations.
- **FR-003**: The book MUST be deployable to GitHub Pages with zero-touch.
- **FR-004**: The book MUST render perfectly on mobile devices.
- **FR-005**: The book MUST support right-to-left (RTL) rendering for Urdu language.
- **FR-006**: The book MUST enable learners to set up a local development environment in ≤ 3 minutes.
- **FR-007**: The book MUST adhere to a total learner cost (hardware + cloud) of ≤ $750.
- **FR-008**: The book MUST be fully open-source (CC-BY-SA-4.0 + Apache-2.0).
- **FR-009**: The book MUST have a repository size after build ≤ 500 MB.
- **FR-010**: The book MUST function on 20 Mbps Pakistani internet connections.
- **FR-011**: The book MUST NOT require paid NVIDIA licenses.
- **FR-012**: The book MUST NOT require paid hosting ever.
- **FR-013**: The book MUST NOT include LMS, certificates, cohorts (out of scope for v1).
- **FR-014**: The book MUST NOT include real robots (out of scope for v1), focusing on simulation primarily, with options for real robots mentioned for advanced learners.
- **FR-015**: The book MUST NOT include languages beyond English + Urdu (out of scope for v1).
- **FR-016**: The book MUST NOT use custom foundation models (out of scope for v1).
- **FR-017**: The book MUST be generated from a single source-of-truth specification YAML/JSON (from constitution).
- **FR-018**: All markdown files MUST be generated by Spec-Kit Plus + Claude Code agents and be git-ignored (from constitution).
- **FR-019**: Minimum 7 dedicated, reusable subagents MUST be committed under `/agents/` (from constitution).
- **FR-020**: Every code block in the book MUST be testable (from constitution).
- **FR-021**: All diagrams MUST be generated from text descriptions using Claude + Mermaid or PlantUML (from constitution).
- **FR-022**: 3D robot previews MUST use embedded GLTF/USD viewers (modelviewer.dev) (from constitution).
- **FR-023**: `npm run build` MUST complete in ≤ 10 minutes on GitHub Actions free runner (from constitution).
- **FR-024**: All dependencies MUST be pinned in `package-lock.json` and Spec-Kit Plus version locked (from constitution).

### Key Entities

- **Student**: A learner interacting with the book.
- **Humanoid Robot**: The target output of the learning process (simulated or real).
- **Book Content**: Chapters, code examples, diagrams, quizzes.
- **Spec-Kit Plus**: The toolchain for generating the book.
- **Claude Code Agents**: AI agents responsible for generating book content.

## Success Criteria *(mandatory)*

## Clarifications

### Session 2025-12-05

- Q: How will the "500+ Pakistani learners" adoption for the Urdu version be tracked or measured, given the zero-cost GitHub Pages hosting? → A: GitHub Analytics

### Measurable Outcomes

- **SC-001**: A student can successfully go from zero to a voice-controlled humanoid (simulated or real) in 13 weeks.
- **SC-002**: The total learner cost (hardware + cloud) is maintained at ≤ $750.
- **SC-003**: The book achieves viral spread, evidenced by sharing from key influencers (Zia, Rehan, Junaid, Wania) on X. Measured by growth of related online communities (e.g., Discord, Reddit) and the number of forks/stars on the GitHub repository.
- **SC-004**: The Urdu version of the book is live and used by 500+ Pakistani learners in the first quarter of its release, tracked via GitHub Analytics.
- **SC-005**: The book is live, zero-cost, and permanently hosted on GitHub Pages and free tiers by November 30, 2025, 6 PM.
- **SC-006**: The repository size after build is strictly ≤ 500 MB.
- **SC-007**: The book functions correctly on internet speeds as low as 20 Mbps, simulating typical Pakistani internet conditions.
- **SC-008**: The book's development and deployment process does not incur any paid NVIDIA licenses or hosting costs.
- **SC-009**: Any learner can fork the repository and have an identical running book locally in ≤ 3 minutes on any machine with Node.js ≥ 20.
- **SC-010**: The Spec-Kit Plus `generate` command produces the entire `/docs/` tree without errors.
- **SC-011**: `npm ci && npm run build` passes in GitHub Actions with zero failures.
- **SC-012**: Visiting any chapter shows a “Generated by Spec-Kit Plus + Claude Code” footer with the exact git commit hash.
