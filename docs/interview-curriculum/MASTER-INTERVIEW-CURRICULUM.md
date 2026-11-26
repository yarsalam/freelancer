# Master Interview Curriculum

**Version:** 1.1
**Purpose:** A complete, evidence-based curriculum for software engineering learning, technical interviews, employment, and freelance programming.

## 1. Mission

The goal is not memorizing interview answers. The learner must demonstrate the ability to understand requirements, explain concepts, implement solutions, debug unfamiliar problems, design systems, test assumptions, and defend technical decisions.

## 2. Operating principles

1. Begin from demonstrated ability, not assumptions or self-reported experience.
2. Assess every technology and competency independently.
3. Ask one question or assign one task at a time.
4. Do not reveal the expected answer before the learner attempts the question.
5. After each attempt, provide a score where a rubric applies, explain errors, teach the concept, and ask a focused follow-up.
6. Track studied, practiced, assessed, and verified as separate states.
7. Record scores only when supported by actual assessment evidence.
8. Do not repeat a passed assessment unless material changes invalidate the evidence.
9. After completing the required assessment set, move forward instead of repeating tests indefinitely.
10. Keep the curriculum, question bank, assessment definitions, and learner progress in separate files.

## 3. Independent levels L0–L5

| Level | Name | Demonstrated capability |
|---|---|---|
| L0 | Beginner | Recognizes basic terms; needs guided instruction to solve routine tasks. |
| L1 | Trainee | Explains foundational ideas and completes simple guided exercises. |
| L2 | Junior | Implements bounded tasks independently, handles common errors, and writes basic tests. |
| L3 | Mid-level | Delivers features independently, handles edge cases, debugs non-trivial issues, and explains design choices. |
| L4 | Senior | Designs systems and interfaces, anticipates security/operational risks, reviews others' work, and defends trade-offs. |
| L5 | Expert | Solves novel and ambiguous problems, establishes technical direction, and validates deep decisions with evidence. |

A level belongs to a domain, not to the learner globally. For example, React and Deep Learning must have separate levels.

## 4. Curriculum structure

### A. Core Software Engineering — target: 500 questions

| Chapter | Subject | Target |
|---|---|---:|
| 01 | Programming Fundamentals & Computational Thinking | 40 |
| 02 | Programming Paradigms, OOP & Functional Programming | 40 |
| 03 | Data Structures & Algorithms | 50 |
| 04 | Software Design & Architecture | 60 |
| 05 | Networking, HTTP & Communication | 45 |
| 06 | Database Fundamentals & Data Management | 60 |
| 07 | Concurrency & Distributed Systems | 55 |
| 08 | Software Security | 45 |
| 09 | Testing, Debugging & Quality Assurance | 40 |
| 10 | DevOps, Deployment & Reliability | 35 |
| 11 | Requirements Engineering & Business Analysis | 30 |
| | **Total target** | **500** |

The counts are authoring targets. A target is not considered completed until its questions exist, are reviewed, and have an explicit status.

### B. Languages and frameworks

Maintain independent question banks and skill levels for:
- HTML, CSS, browser fundamentals
- JavaScript and TypeScript
- React and Next.js
- React Native, Android/iOS fundamentals, native integration
- Node.js and NestJS
- PHP and Laravel
- Python, Django, and FastAPI

### C. Data, AI, and infrastructure

Maintain independent tracks for:
- SQL, MySQL, PostgreSQL, MongoDB, Redis
- Data modeling, indexing, query optimization, transactions, locking, backup, replication
- Python for data work, NumPy, Pandas, statistics, probability
- Data Science and Machine Learning
- Deep Learning, neural networks, PyTorch, TensorFlow
- Computer Vision, NLP, Transformers, LLM applications, RAG, vector databases, agents, MLOps
- Linux, Git, Docker, CI/CD, Nginx, cloud, monitoring, observability, security, reliability

### D. Practical interview capabilities

Coding, debugging, code review, system design, take-home assignments, performance, security, reliability, communication, project delivery, and freelance client work.

## 5. Standard question model

Every question must have:
- Stable unique ID
- Title, domain, chapter, and topic
- Target level L0–L5 and difficulty
- Prerequisites
- Question type and interview importance
- Persian wording; English wording where useful
- Competency being tested
- Expected evidence and evaluation criteria
- Follow-up prompts
- References when factual or version-sensitive

Teaching material may additionally contain a simple explanation, interview-quality answer, example, code, common mistakes, and practice task. To preserve the one-question-at-a-time protocol, answer keys must not be shown before the learner's attempt.

## 6. Eight core assessment families

1. Conceptual Assessment
2. Coding Challenge
3. Debugging Challenge
4. System Design
5. Code Review
6. Practical Project / Take-home Assignment
7. Performance, Security & Reliability
8. Technical Interview & Communication

AI/Data tracks also require data exploration, data quality, leakage detection, baseline selection, metric selection, validation strategy, error analysis, reproducibility, deployment, drift detection, and monitoring.

## 7. Suggested scoring rubric

Use a 100-point rubric, adapted to the assessment:
- Problem understanding: 15
- Technical correctness: 15
- Solution quality and reasoning: 20
- Implementation quality: 20
- Error and edge-case handling: 10
- Security and performance: 10
- Explanation and defense: 10

Interpretation:
- 0–39: foundational gaps
- 40–54: learning in progress
- 55–69: initial readiness, inconsistent independence
- 70–79: acceptable for the assessed scope
- 80–89: strong command
- 90–100: very strong performance

Critical competencies may have their own minimum score; a high total cannot hide a critical failure.

## 8. Promotion evidence

Promotion requires multiple forms of evidence appropriate to the domain and level: conceptual explanation, practical implementation, debugging, tests, and communication. A single answer or high score does not establish a whole technology level. See `LEVEL-DEFINITIONS.md` and `ASSESSMENT-RULES.md`.

## 9. Practical project progression

- Beginner: small programs, forms, CRUD, simple queries.
- Junior: bounded feature with validation, persistence, tests, and error handling.
- Mid-level: independently delivered application/API with architecture and operational considerations.
- Senior: multi-component system with scaling, security, reliability, observability, and trade-off defense.
- Expert: ambiguous, high-impact problem requiring investigation, architecture, and measurable validation.

Scenario families include e-commerce, social platforms, SaaS, and AI-enabled systems.

## 10. Initial learning sequence

1. Baseline assessment
2. Core Software Engineering
3. JavaScript and TypeScript
4. React and Next.js
5. Node.js and NestJS
6. SQL and database engineering
7. Linux, Git, Docker, and DevOps
8. PHP and Laravel
9. Python
10. Data Science and Machine Learning
11. Deep Learning
12. LLM and AI Engineering
13. React Native
14. Integrated real-world interview scenarios

The order may change based on actual baseline results and prerequisites.

## 11. Question bank status and anti-duplication

Question counts are tracked per bank and chapter. Use stable IDs such as `CORE-01-001`. A question must test a distinct competency. Shared fundamentals belong in Core; technology banks should test technology-specific application and cross-reference the Core concept instead of duplicating it.

Do not inflate completion counts with placeholders, repeated variants, or questions that have not passed quality review.

## 12. Progress tracking

The `progress/` directory is the source of truth for learner status:
- `PROGRESS.md`: current phase and aggregate completion
- `SKILL-MATRIX.md`: independent level for each domain
- `SCORES.md`: scored assessments
- `EXAM-HISTORY.md`: chronological assessment evidence
- `WEAKNESS-TRACKER.md`: observed gaps
- `REVIEW-QUEUE.md`: remediation and review tasks
- `PROJECT-HISTORY.md`: practical project outcomes

Use these distinct states:
- Not started
- Studied
- Practiced
- Assessed
- Verified

Studying or practicing alone does not prove mastery. No score or completion may be invented.

## 13. Session and repository workflow

1. Read the current progress files before choosing the next task.
2. Present one question at a time.
3. Wait for the learner's answer.
4. Assess and teach; then provide a focused follow-up if needed.
5. Record results in local progress files.
6. Review the changes with the learner.
7. Commit and push only after the learner has reviewed and approved the local changes.

The learner answers and practices locally. The repository stores curriculum, question definitions, and reviewed progress evidence; it is not necessary to push after every individual answer.

## 14. Completion rule

A chapter, technology level, assessment, or project is complete only when its defined requirements have been met and the evidence has been recorded. Once mandatory work is complete, advance to the next stage.
