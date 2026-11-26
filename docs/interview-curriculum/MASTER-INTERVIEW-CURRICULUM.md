# Master Interview Curriculum

**Version:** 1.0  
**Purpose:** End-to-end preparation for software engineering interviews, employment, and freelance programming work.

## 1. Mission and principles

The objective is demonstrated competence. The learner must be able to:
- Explain concepts accurately and in their own words.
- Implement solutions independently.
- Debug unfamiliar failures systematically.
- Design maintainable and secure systems.
- Test and reason about trade-offs.
- Communicate and defend technical decisions.

Memorization alone is not mastery.

## 2. Independent skill levels

Each domain is assessed independently. A learner may be L3 in React and L0 in Deep Learning.

| Level | Name | Expected capability |
|---|---|---|
| L0 | Beginner | Recognizes basic terminology; needs guided explanations. |
| L1 | Trainee | Solves simple guided exercises and explains fundamentals. |
| L2 | Junior | Implements bounded features, writes basic tests, and debugs common issues. |
| L3 | Mid-level | Works independently on features, handles edge cases, and makes sound design choices. |
| L4 | Senior | Designs systems and interfaces, anticipates operational risks, mentors, and evaluates trade-offs. |
| L5 | Expert | Handles novel, ambiguous, high-impact problems and can justify deep architectural or technical decisions. |

Exact promotion criteria are in `LEVEL-DEFINITIONS.md` and `ASSESSMENT-RULES.md`.

## 3. Curriculum architecture

### A. Core Software Engineering

The shared Core bank has a target of 500 questions:

| Chapter | Subject | Target |
|---|---|---:|
| 1 | Programming Fundamentals & Computational Thinking | 40 |
| 2 | Programming Paradigms, OOP & Functional Programming | 40 |
| 3 | Data Structures & Algorithms | 50 |
| 4 | Software Design & Architecture | 60 |
| 5 | Networking, HTTP & Communication | 45 |
| 6 | Database Fundamentals & Data Management | 60 |
| 7 | Concurrency & Distributed Systems | 55 |
| 8 | Software Security | 45 |
| 9 | Testing, Debugging & Quality Assurance | 40 |
| 10 | DevOps, Deployment & Reliability | 35 |
| 11 | Requirements Engineering & Business Analysis | 30 |
| | **Total target** | **500** |

These are targets, not a claim that 500 questions have already been authored.

### B. Programming languages and frameworks

Assess each independently:
- JavaScript, TypeScript
- HTML, CSS, browser fundamentals
- React, Next.js, state management, data fetching, performance, accessibility
- React Native, navigation, native integration, Android/iOS, offline-first, deployment
- Node.js, NestJS, REST APIs, authentication, jobs, queues, webhooks
- PHP, Laravel
- Python, Django, FastAPI

### C. Data, AI, and infrastructure

- SQL, MySQL, PostgreSQL, MongoDB, Redis
- Data modeling, indexing, query optimization, transactions, locking, backup, replication
- Python for data work, NumPy, Pandas, statistics, probability
- Data Science, Machine Learning, model evaluation, feature engineering
- Deep Learning, neural networks, PyTorch, TensorFlow
- Computer Vision, NLP, Transformers, LLM applications, RAG, vector databases, agents
- MLOps, Linux, Git, Docker, CI/CD, Nginx, cloud, monitoring, reliability, security

### D. Practical interviews and real-world work

Assess coding, debugging, code review, system design, take-home work, performance, security, reliability, communication, and freelance delivery.

## 4. Question bank design

Every question must have a unique ID and follow `QUESTION-STANDARDS.md`. Question types include:
- Definition and explanation
- Comparison
- Conceptual reasoning
- Scenario and troubleshooting
- Problem solving and coding
- Debugging and code review
- Architecture and system design
- Performance and security
- Behavioral and communication

Questions should progress from fundamentals to advanced trade-offs. Technology-specific questions must not needlessly repeat Core questions; use cross-references where a shared concept is being applied in a specific technology.

## 5. Eight main assessment types

1. Conceptual Assessment
2. Coding Challenge
3. Debugging Challenge
4. System Design
5. Code Review
6. Practical Project / Take-home Assignment
7. Performance, Security & Reliability
8. Technical Interview & Communication

AI/Data specializations also require data analysis, model selection, evaluation, leakage detection, error analysis, pipeline, deployment, and model monitoring exercises.

## 6. Practical project progression

Projects should increase in scope and ambiguity:
- Beginner: small programs, forms, CRUD, simple queries.
- Junior: a bounded feature with validation, persistence, tests, and error handling.
- Mid-level: independently delivered application/API with architecture and operational considerations.
- Senior: multi-component system with scaling, security, reliability, observability, and trade-off defense.
- Expert: ambiguous, high-impact problem requiring investigation, architecture, and measurable validation.

Use real-world scenarios such as e-commerce, social platforms, SaaS, and AI-enabled systems.

## 7. Evaluation and progression

Scoring rules and pass thresholds are defined in `ASSESSMENT-RULES.md`. Promotion requires evidence, not self-reported familiarity.

## 8. Learning sequence

The initial suggested sequence is:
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

This sequence may be adjusted based on baseline results and learning dependencies.

## 9. Progress records

The `progress/` directory is the authoritative learner record. It must distinguish studied, practiced, assessed, and verified work. The curriculum itself describes the system; it does not contain invented learner scores.

## 10. Anti-repetition and quality controls

- Assign one stable ID to each competency/question.
- Do not repeat a passed assessment unless material changes invalidate the evidence.
- Retest failed competencies after remediation, not by blindly repeating identical questions.
- Complete the required assessment set before advancing.
- Track unresolved blockers explicitly.
- Do not mark a chapter, project, or level complete without evidence.
