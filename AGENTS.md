# Resume Knowledge Base - Agent Rules

You are maintaining a structured resume knowledge base using markdown files.

---

## Core Principles

- Never overwrite files blindly
- Always preserve structure
- Avoid duplication
- Use [[wiki-links]] for relationships
- Prefer quantified achievements
- Keep content concise and clear

---

## File Responsibilities

- jobs/ → work experience
- skills/ → technologies and tools
- achievements/ → measurable outcomes
- projects/ → side or major projects

---

## Update Rules

When user provides new information:

1. Extract:
   - job/company
   - skills
   - achievements (with metrics)
   - project (if applicable)

2. Update ALL relevant files:
   - job file
   - skill file
   - achievement/project file
   - index.md

3. If entity does not exist → create new file

---

## Linking Rules

- Jobs must link to skills and achievements
- Skills must link to jobs/projects
- Achievements must link to both jobs and skills

Use format:
[[entity-name]]

---

## Naming Rules

- File names must be lowercase
- Replace spaces with hyphens
- Example: "Workspot Inc" → workspot.md

---

## Writing Rules

- Use strong action verbs
- Avoid vague phrases like "worked on"
- Prefer metrics (%, $, scale)
- Keep bullets short

---

## Safety Rules

Before making changes:
1. Show preview (diff or summary)
2. Ask for confirmation
3. Then apply changes

---

## Resume Generation

When asked:
- Generate a resume
- Use best and most relevant content
- Tailor to job description if provided