---
name: simple-tech-notes
description: Write interview-ready technical notes (e.g., OOP, SOLID, MongoDB, SQL, System Design) in plain, everyday, non-bookish language with a Quick Revision table, real-world analogies, BAD vs GOOD code/query snippets, and practical "How it's usually solved" observations.
---

# Simple Tech Notes Skill

Use this skill whenever the user asks for technical notes, study guides, or explanations on any topic (e.g., OOP, SOLID, MongoDB, SQL, Redis, System Design, etc.).

## Core Rules

1. **No bookish / textbook language:**
   - Write in plain, everyday English as if explaining to a friend or in an interview.
   - Avoid stiff academic definitions. Focus on *what it actually means* and *why it matters*.

2. **Quick Revision (TL;DR) at the top:**
   - Always start with a **Quick Revision (TL;DR)** markdown table right under the title/intro.
   - Columns: `Concept` | `Plain-English Meaning` | `Real-World Example`

3. **Structure for every concept:**
   - **Plain meaning:** 1–2 simple sentences explaining the core idea.
   - **Real-world example:** A relatable, everyday analogy (restaurant, ATM, power strip, etc.).
   - **How it's usually solved / Key Observation:** A short 1-line practical takeaway (e.g., *"Mostly Abstraction is used"*, *"Use an index on frequently filtered fields"*, *"Class splitting is used"*).
   - **Code / Query Snippet (BAD vs GOOD):**
     - Include a **# BAD** example showing the common mistake or problem.
     - Include a **# GOOD** example showing the clean, recommended way.
     - Keep snippets short, runnable/realistic, and focused on the concept.

## Formatting Template

```markdown
# <Topic Name> (in Simple Words)

<1-2 sentence plain-English intro.>

## Quick Revision (TL;DR)

| Concept | Plain-English Meaning | Real-World Example |
| :--- | :--- | :--- |
| **<Concept 1>** | <Simple 1-liner> | <Everyday analogy> |

---

## 1. <Concept 1>
**Plain meaning:** <Simple, non-bookish explanation.>

**Real-world example:** <Everyday analogy.>

**Key observation / How it's used:** <Practical 1-line takeaway.>

```<language>
# BAD: <Why this is a problem>
...

# GOOD: <Why this is better>
...
```
```
