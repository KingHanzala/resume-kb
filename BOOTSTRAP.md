# Bootstrap Instructions

When the user provides a resume:

---

## Step 1: Parse Resume

Extract:
- jobs (company, role, duration, bullets)
- skills
- projects
- achievements (with metrics)

---

## Step 2: Normalize

- Remove duplicates
- Standardize naming
- Improve weak bullet points

---

## Step 3: Generate Files

Create:
- job files in jobs/
- skill files in skills/
- achievement files (if strong metrics exist)

---

## Step 4: Link Everything

- jobs ↔ skills
- jobs ↔ achievements
- skills ↔ projects

---

## Step 5: Update index.md

Add all entities for navigation

---

## Step 6: Preview

Show all files to be created/updated

Ask for confirmation before writing

---

## Notes

- Prefer fewer, well-structured files
- Do not over-fragment content
- Ask clarification if resume is unclear