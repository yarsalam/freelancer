# Contribution and Maintenance Rules

## Adding a question

Every question must:
1. Have a unique, stable ID.
2. Belong to one primary domain and topic.
3. Specify target level, difficulty, prerequisites, and question type.
4. State the competency being tested.
5. Avoid duplicating an existing question without a clear reason.
6. Include evaluation criteria and, where appropriate, follow-up prompts.
7. Separate a beginner-friendly explanation from an interview-quality answer.

Use `templates/QUESTION-TEMPLATE.md`.

## Adding an assessment

Every assessment must define:
- Purpose and target level
- Allowed time and tools
- Inputs and expected deliverables
- Scoring rubric and critical failure conditions
- Evidence to retain
- Pass threshold and next step

Use `templates/EXAM-REPORT-TEMPLATE.md` for the result.

## Updating learner progress

Only update progress after an actual learning, practice, or assessment event.
Never fabricate scores, completion, dates, or skill levels.
Keep the evidence reference and assessment ID alongside each verified result.

## IDs

Suggested prefixes:
- `CORE` — shared software engineering
- `JS`, `TS`, `REACT`, `NEXT`, `RN`
- `NODE`, `NEST`, `PHP`, `LARAVEL`, `PY`
- `DB`, `SQL`, `MYSQL`, `POSTGRES`, `REDIS`
- `DS`, `ML`, `DL`, `AI`
- `DEVOPS`, `SD` — system design

Example: `CORE-07-023`, `NEST-04-012`.

## Review checklist

- Is the content technically correct and current?
- Is the question unambiguous?
- Does it test a distinct competency?
- Is the difficulty appropriate?
- Can the answer be evaluated consistently?
- Are references credible and relevant?
