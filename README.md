# 🎓 Teaching Tools

### AI-powered assessment generation for teachers using Claude Code

**Teaching Tools** is a Claude Code plugin marketplace designed for educators who want to transform existing course material into **structured, curriculum-aligned, ready-to-print assessments**.

Give it course material in the form of **text, notes, photos, slides, or PDFs**, choose the type of assessment you need, and the `paper-forge` plugin handles the complete workflow — from analyzing source material and designing the assessment blueprint to writing, reviewing, and assembling the final **PDF and DOCX documents**.

> **From teaching material → structured assessment → print-ready paper.**

---

## ✨ Why Teaching Tools?

Creating a high-quality assessment manually can involve several repetitive steps:

```text
Course Material
      ↓
Read & Understand Content
      ↓
Select Important Topics
      ↓
Decide Question Types
      ↓
Assign Marks
      ↓
Balance Difficulty
      ↓
Write Questions
      ↓
Review for Ambiguity
      ↓
Format the Paper
      ↓
Print
```

Teaching Tools turns this into a structured, repeatable workflow:

```text
Course Material
      ↓
┌─────────────────────────┐
│    Paper Forge Pipeline │
├─────────────────────────┤
│ 1. Read Material        │
│ 2. Resolve Specification│
│ 3. Build Blueprint      │
│ 4. Write Items          │
│ 5. Critique             │
│ 6. Assemble             │
└────────────┬────────────┘
             ↓
    ┌────────┴────────┐
    ↓                 ↓
  PDF               DOCX
    ↓                 ↓
        Print / Share
```

The focus is not simply generating questions with AI. The system is designed to produce **traceable, balanced, reviewed assessments grounded in the supplied teaching material**.

---

# 🚀 Features

## 📚 Material-to-Assessment Generation

Generate assessments directly from:

* 📄 Pasted course material
* 📝 Photos of handwritten notes
* 📊 Presentation slides
* 📑 PDF documents
* 📖 Other supplied teaching material

The generated questions are grounded in the provided source material rather than relying on unrelated outside knowledge.

---

## 📝 Four Assessment Types

### 📘 Final Exam

`/paper-forge:final-exam`

Creates a comprehensive, graded examination covering the supplied syllabus.

Includes:

* Multiple sections
* Mark allocation
* Topic coverage
* Difficulty balancing
* Bloom's Taxonomy levels
* Internal choice where appropriate
* Answer support
* Source traceability
* Print-ready formatting

---

### 🧪 Class Test

`/paper-forge:class-test`

Creates a focused **20-mark assessment** based on specified topics.

Designed for:

* Chapter tests
* Unit tests
* Classroom assessments
* Topic-level evaluation

The workflow also generates a **misconception map** to identify areas where students may commonly struggle.

---

### 📖 Practice Sheet

`/paper-forge:practice-sheet`

Creates an ungraded practice worksheet organized as a **difficulty ladder**.

Can include:

* Progressive difficulty
* Hints
* Worked examples
* Practice questions
* Concept reinforcement

Ideal for homework, revision, and self-paced learning.

---

### ⚡ Quick Quiz

`/paper-forge:quick-quiz`

Generates a concise **8-item recall quiz** focused on a single concept.

Useful for:

* Warm-up activities
* Exit tickets
* Revision
* Quick knowledge checks
* Classroom engagement

---

# 🧠 Assessment Generation Pipeline

All four assessment types share a common six-phase pipeline.

```text
┌─────────────────────────────────────────┐
│       PAPER-FORGE GENERATION FLOW       │
└─────────────────────────────────────────┘

  1. READ MATERIAL
           ↓
  2. RESOLVE SPECIFICATION
           ↓
  3. BUILD BLUEPRINT
           ↓
  4. WRITE ITEMS
           ↓
  5. CRITIQUE
           ↓
  6. ASSEMBLE
           ↓
     FINAL ASSESSMENT
```

### Phase 1 — Read Material

The supplied course material is analyzed to identify relevant concepts, topics, terminology, and source locations.

### Phase 2 — Resolve Specification

The assessment requirements are established, including:

* Assessment type
* Marks
* Sections
* Topic scope
* Difficulty
* Question requirements
* Formatting requirements

### Phase 3 — Build Blueprint

Before question text is generated, the system creates an assessment blueprint defining:

* Question slots
* Marks
* Topic weightage
* Bloom's Taxonomy levels
* Difficulty distribution
* Coverage requirements

### Phase 4 — Write Items

Questions are generated according to the blueprint.

Each item includes:

* Question text
* Expected answer
* Marks
* Source anchor
* Relevant assessment metadata

### Phase 5 — Critique

Generated items are reviewed for:

* Ambiguity
* Duplication
* Incorrect difficulty
* Poor wording
* Imbalanced coverage
* Unsupported content

### Phase 6 — Assemble

The approved items are assembled into the final assessment and exported into professional document formats.

---

# 🤖 Multi-Agent Architecture

The `paper-forge` plugin uses a specialized multi-agent workflow.

```text
                         ┌───────────────────┐
                         │   Course Material │
                         └─────────┬─────────┘
                                   ↓
                         ┌───────────────────┐
                         │  Paper-Forge      │
                         │   Orchestrator    │
                         └─────────┬─────────┘
                                   ↓
                  ┌────────────────────────────────┐
                  │        Assessment Blueprint    │
                  └───────────────┬────────────────┘
                                  ↓
                     ┌────────────────────────┐
                     │   blueprint-architect  │
                     │                        │
                     │ Slots                  │
                     │ Marks                  │
                     │ Bloom levels           │
                     │ Topic weightage         │
                     └────────────┬───────────┘
                                  ↓
                     ┌────────────────────────┐
                     │      item-writer       │
                     │                        │
                     │ Questions              │
                     │ Answers                │
                     │ Source anchors         │
                     └────────────┬───────────┘
                                  ↓
                     ┌────────────────────────┐
                     │     paper-critic       │
                     │                        │
                     │ Ambiguity              │
                     │ Duplication            │
                     │ Difficulty             │
                     │ Quality                │
                     └────────────┬───────────┘
                                  ↓
                         ┌───────────────────┐
                         │ Final Assessment  │
                         │                   │
                         │ PDF + DOCX        │
                         └───────────────────┘
```

---

# 🧩 Specialized Agents

## `blueprint-architect`

Plans the assessment **before any question text is written**.

Responsible for:

* Question slots
* Marks allocation
* Topic distribution
* Bloom's Taxonomy levels
* Difficulty balance
* Assessment structure

This separation helps prevent the question-writing stage from determining the paper structure reactively.

---

## `item-writer`

Converts blueprint slots into actual assessment items.

Produces:

* Question text
* Expected answers
* Marks
* Source anchors
* Required item metadata

Each question is tied back to its intended blueprint slot.

---

## `paper-critic`

Acts as the quality-control layer.

Reviews generated items for:

* Ambiguity
* Duplicate questions
* Difficulty imbalance
* Unsupported claims
* Poor question construction
* Coverage problems

Only after this review does the assessment move to the assembly stage.

---

# 🔎 Source Traceability

One of the core design principles is **source-grounded assessment generation**.

Every generated assessment item must be traceable to a specific location in the supplied teaching material.

```text
Source Material
      │
      ├── Topic A
      │     ├── Source line
      │     └── Source line
      │
      ├── Topic B
      │     ├── Source line
      │     └── Source line
      │
      └── Topic C
            └── Source line
                    ↓
             Assessment Item
```

This provides a clear chain:

**Source → Blueprint → Question → Answer**

The objective is to minimize fabricated content and ensure that generated questions remain relevant to the material provided by the teacher.

---

# 📦 Plugin

## `paper-forge`

The primary assessment-generation plugin in this marketplace.

| Assessment        | Command                       | Output                              |
| ----------------- | ----------------------------- | ----------------------------------- |
| 📘 Final Exam     | `/paper-forge:final-exam`     | Full-syllabus graded examination    |
| 🧪 Class Test     | `/paper-forge:class-test`     | 20-mark topic-focused test          |
| 📖 Practice Sheet | `/paper-forge:practice-sheet` | Difficulty-based practice worksheet |
| ⚡ Quick Quiz      | `/paper-forge:quick-quiz`     | 8-item concept recall quiz          |

All skills share the same underlying six-phase generation pipeline and specialized subagents.

For implementation details, see:

`plugins/paper-forge/README.md`

---

# 🛠️ Installation

## Add the Marketplace

From Claude Code:

```bash
claude plugin marketplace add nikikothari/teaching-tools
```

## Install `paper-forge`

```bash
claude plugin install paper-forge@teaching-tools
```

Once installed, the assessment skills are available through Claude Code.

---

# 💻 Usage

After installing the plugin, invoke the assessment type you need.

### Final Exam

```text
/paper-forge:final-exam
```

### Class Test

```text
/paper-forge:class-test
```

### Practice Sheet

```text
/paper-forge:practice-sheet
```

### Quick Quiz

```text
/paper-forge:quick-quiz
```

Provide the required course material and assessment requirements when prompted.

---

# 🧪 Example Workflow

A teacher could provide:

```text
Course:
Introduction to Python

Topics:
- Variables
- Data Types
- Operators
- Conditional Statements
- Loops

Assessment:
20-mark class test
```

The system then:

```text
Course Material
      ↓
Topic Analysis
      ↓
Assessment Specification
      ↓
Blueprint
      ↓
Question Generation
      ↓
Quality Review
      ↓
Source Validation
      ↓
Document Assembly
      ↓
📄 Final PDF
📄 Final DOCX
```

---

# 🧑‍🏫 Designed for Educators

Teaching Tools is intended for use cases such as:

* School teachers
* College faculty
* Tutors
* Coaching institutes
* Training organizations
* Course creators
* Instructional designers

### Common use cases

**Weekly classroom tests**

Create a focused assessment from the material covered during the week.

**Revision worksheets**

Generate progressively difficult practice questions before an examination.

**Unit tests**

Create assessments around selected chapters or concepts.

**Final examinations**

Generate structured papers covering a larger portion of the curriculum.

**Quick classroom quizzes**

Create short recall-based quizzes for rapid knowledge checks.

---

# 📁 Repository Structure

```text
teaching-tools/
│
├── plugins/
│   │
│   └── paper-forge/
│       │
│       ├── .claude-plugin/
│       │   └── plugin.json
│       │
│       ├── skills/
│       │   ├── final-exam/
│       │   ├── class-test/
│       │   ├── practice-sheet/
│       │   └── quick-quiz/
│       │
│       ├── agents/
│       │   ├── blueprint-architect/
│       │   ├── item-writer/
│       │   └── paper-critic/
│       │
│       └── README.md
│
├── LICENSE
└── README.md
```

---

# 🔧 Local Development

To work on the `paper-forge` plugin locally:

```bash
claude --plugin-dir ./plugins/paper-forge
```

This loads the plugin directly from the local repository, allowing you to iterate without publishing changes.

---

## Validate the Plugin

Run the Claude Code plugin validator:

```bash
claude plugin validate ./plugins/paper-forge --strict
```

Using `--strict` helps identify structural and configuration issues before publishing.

---

# 📦 Publishing

The repository can be published as a Claude Code plugin marketplace.

### Release workflow

**1. Push the repository to GitHub**

```bash
git add .
git commit -m "Prepare teaching-tools release"
git push
```

**2. Set the plugin version**

Update:

```text
plugins/paper-forge/.claude-plugin/plugin.json
```

with the desired release version.

For example:

```json
{
  "version": "1.0.0"
}
```

### Development note

During active development, leaving the version unset can be useful.

Claude Code caches plugins based on their version string, so when iterating on a published version, changing the version helps ensure new commits are picked up.

---

# 🗺️ Roadmap

Potential future additions include:

* [ ] Multiple-choice question specialist
* [ ] Question-bank generation
* [ ] Answer-key-only generation
* [ ] Rubric generation
* [ ] Lesson-plan generator
* [ ] Assignment generator
* [ ] Worksheet templates
* [ ] Institution branding
* [ ] Custom school/college headers
* [ ] Difficulty customization
* [ ] Curriculum-standard mapping
* [ ] More export formats
* [ ] Assessment regeneration at the item level
* [ ] Question-bank reuse across multiple assessments
* [ ] Improved multilingual assessment generation

---

# 🧱 Design Principles

### 1. Blueprint Before Questions

The system defines the structure and requirements of the assessment **before generating question text**.

This helps maintain consistent:

* Marks
* Coverage
* Difficulty
* Question distribution

---

### 2. Source-Grounded Generation

Assessment content should originate from the supplied teaching material.

The system is designed to avoid introducing unrelated information or requiring students to know material that was not provided.

---

### 3. Specialized Agents

Different responsibilities are separated across dedicated agents rather than relying on a single monolithic generation step.

```text
Planning → Writing → Critique
```

This makes the workflow easier to reason about and extend.

---

### 4. Quality Before Assembly

Questions are reviewed before they become part of the final paper.

```text
Generate
   ↓
Critique
   ↓
Fix / Reject
   ↓
Approve
   ↓
Assemble
```

---

### 5. Teacher-Controlled Output

AI generates and structures the assessment, but the teacher remains responsible for reviewing the final material before distributing it to students.

---

# 🎯 Project Vision

Teaching Tools aims to make assessment creation less repetitive without reducing the teacher's control over the learning process.

The long-term vision is a modular **AI teaching assistant toolkit** where educators can move from:

```text
Teaching Material
       ↓
Assessment
       ↓
Practice
       ↓
Evaluation
       ↓
Feedback
       ↓
Improvement
```

using specialized Claude Code plugins.

---

# 📚 Documentation

Detailed architecture and implementation information for the assessment generator is available in:

```text
plugins/paper-forge/README.md
```

---

# 🤝 Contributing

Contributions are welcome.

If you would like to improve the project:

```bash
git fork
git clone
git checkout -b feature/your-feature
```

Make your changes, validate the plugin, and submit a pull request.

When contributing new assessment skills or agents, please maintain the project's core principles:

* Source grounding
* Clear separation of responsibilities
* Explicit assessment specifications
* Quality review before assembly
* Teacher control over generated content

---

# 📄 License

This project is licensed under the **MIT License**.

Copyright © **Niki Kothari**

See [`LICENSE`](LICENSE) for the complete license text.

---

# 👨‍💻 Author

**Niki Kothari**

Software Developer | Generative AI | Python | AI-Assisted Development

Building practical AI-powered tools that combine **software engineering, agentic workflows, and real-world productivity use cases**.

---

## ⭐ Support the Project

If you find **Teaching Tools** useful or interesting:

* ⭐ Star the repository
* 🍴 Fork the project
* 🐛 Report issues
* 💡 Suggest new teaching workflows
* 🤝 Contribute improvements

---


### 🎓 Teaching Tools

**Turn course material into assessments — faster, consistently, and with AI.**

Built for educators. Powered by Claude Code. Designed for practical teaching.


