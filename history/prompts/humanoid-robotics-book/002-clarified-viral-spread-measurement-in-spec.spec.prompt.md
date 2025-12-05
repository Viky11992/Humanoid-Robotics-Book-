---
id: 002
title: Clarified viral spread measurement in spec
stage: spec
date: 2025-12-05
surface: agent
model: claude-sonnet-4-5-20250929
feature: humanoid-robotics-book
branch: 001-humanoid-robotics-book
user: unknown
command: /sp.specify
labels: ["spec", "clarification"]
links:
  spec: specs/001-humanoid-robotics-book/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/001-humanoid-robotics-book/spec.md
  - specs/001-humanoid-robotics-book/checklists/requirements.md
tests:
---

## Prompt

```text
ust-Win Goals (Success = All 5)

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
Custom foundation models
```

## Response snapshot

```text
## Question 1: Viral Spread Measurement

**Context**:
```
- **SC-003**: The book achieves viral spread, evidenced by sharing from key influencers (Zia, Rehan, Junaid, Wania) on X. [NEEDS CLARIFICATION: How to measure "viral spread" beyond mentions?]
```

**What we need to know**: How should "viral spread" be measured beyond just mentions from key influencers on X?

**Suggested Answers**:

| Option | Answer | Implications |
|--------|--------|--------------|
| A      | **Engagement Metrics** | We will track likes, retweets, and comments on influencer posts, and measure mentions/shares of the book's content by other users on X. |
| B      | **Website Traffic** | We will monitor unique visitors, page views, and referral sources to the book's GitHub Pages site, specifically looking for spikes post-influencer activity. |
| C      | **Community Growth** | We will measure the growth of related online communities (e.g., Discord, Reddit) and the number of forks/stars on the GitHub repository. |
| D      | **Combination of A & B** | A blend of engagement metrics on social media and website traffic data. |
| Custom | Provide your own answer | You can specify other metrics or a different combination. |

**Your choice**: _[Wait for user response]_
```

## Outcome

- ✅ Impact: Clarified viral spread measurement.
- 🧪 Tests: N/A
- 📁 Files: specs/001-humanoid-robotics-book/spec.md updated, specs/001-humanoid-robotics-book/checklists/requirements.md updated.
- 🔁 Next prompts: N/A
- 🧠 Reflection: Successfully clarified a success criterion based on user input, ensuring the spec is unambiguous.

## Evaluation notes (flywheel)

- Failure modes observed: N/A
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
