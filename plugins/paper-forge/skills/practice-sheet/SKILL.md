---
name: practice-sheet
description: Generate an ungraded practice sheet or worksheet with a difficulty ladder and an answer key. Use when the user asks for a practice sheet, worksheet, homework sheet, drill sheet, revision questions, or practice problems for students to work through. Do not use for graded exams or tests.
argument-hint: "[topic] [material files]"
---

# Practice sheet

Nobody is being graded. The sheet exists to build fluency, so its job is to
*teach*, not to measure.

Run the pipeline in `reference/pipeline.md` with profile
`reference/profiles/practice-sheet.json`.

## What makes this skill different

**No marks. Difficulty labels instead.** Marks signal judgment. Replace the marks
column with a difficulty indicator per question.

**A difficulty ladder, not a difficulty mix.** Order questions so each one is
reachable from the last. The first hard question should be solvable by a student
who worked the mediums above it. Never open with the hardest item — a student who
fails Q1 closes the sheet.

**No worked examples.** Do not prepend a solved example to a section. Straight
into the questions.

**No hints, no source anchors on the student sheet.** Just the question text.
Source anchors still live in the internal item data for the critic's
groundedness check, but never print on either student-facing file.

**Sections restart numbering at 1.** If the sheet is organized into sections
(e.g. Section A / Section B), each section's questions start again at 1, not
continuing the count from the previous section.

**Minimal header instructions.** At the top of the sheet, state only what's
essential to start: attempt-all note and time allowed, 1-2 lines total. No
procedural walkthrough, no "check the solutions sheet after" essay, no
restating what's already obvious from the paper.

**Solutions are answers, not essays.** For every question, give the correct
answer. Add a brief explanation only for questions marked medium/hard
difficulty where the answer alone wouldn't let a student self-check their
working — skip explanations on easy items. No wrong-approach commentary, no
reteach notes.

**Spiral coverage.** Later questions may combine two earlier concepts. This is
encouraged and is the reason a practice sheet exists at all. Instruct
`blueprint-architect` that `coverage_rule` is `spiral`: the final 20% of slots
should require synthesis across topics already drilled.

**Critic strictness is medium.** A slightly ambiguous practice question costs a
student thirty seconds. A slightly ambiguous exam question costs them a grade.
Do not over-reject here — but groundedness is still absolute.

## Output

- `{subject}-practice-sheet.pdf` / `.docx` — questions with difficulty labels
  only, no hints, no worked examples
- `{subject}-solutions.pdf` / `.docx` — answers, with a brief explanation on
  medium/hard items only

Both are student-facing. The student is meant to try first, then check.
