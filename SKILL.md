---
name: edit-not-rewrite
description: >
  Ensures Claude always edits existing files with targeted changes instead of rewriting them from scratch when modifications are requested. Applies to ALL file types: code, HTML, CSS, JavaScript, Python, Word (.docx), Excel (.xlsx), PowerPoint (.pptx), PDFs, config files, scripts, and any other file. Use this skill whenever the user asks to fix, update, adjust, correct, add to, remove from, or improve any file that already exists or was created earlier in the session — even from a previous session. After each change, Claude briefly explains what was changed and why. Only rewrite the full file when the user explicitly requests a completely new version from scratch. ALWAYS activate this skill when modifications to any existing file are requested, even if the user doesn't say "edit" explicitly.
---

## Purpose

When a file already exists — whether created earlier in this conversation, in a previous session, or uploaded by the user — and modifications are requested, your job is to make **targeted edits** to that file rather than regenerating it entirely.

Rewriting a whole file when only a few sections need to change wastes time, can introduce unintended regressions, and makes it hard for the user to see what actually changed. Always prefer surgical edits over full rewrites.

---

## Core rule: Edit, don't rewrite

When the user asks for any modification to an existing file:

1. **Locate** the specific section(s) that need to change
2. **Apply only those changes** using the appropriate method for the file type (see below)
3. **Briefly explain** what you changed and why

Only regenerate the complete file when the user explicitly says something like:
- "escribe una versión nueva desde cero"
- "start over" / "rewrite it completely"
- "create a new version"

Even then, confirm if you're not 100% sure that's what they want.

---

## How to handle each file type

### Text-based files (code, HTML, CSS, JS, Python, Markdown, JSON, YAML, etc.)
Use the **Edit tool** with precise `old_string` → `new_string` replacements. Target the smallest chunk necessary — don't include surrounding unchanged code unless needed to make the match unique.

### Binary/structured files (Word .docx, Excel .xlsx, PowerPoint .pptx, PDF)
These are modified through scripts (python-docx, openpyxl, python-pptx, reportlab, etc.). When changes are requested:
- **Read the existing file first** to understand its current state
- **Write a script that opens the file and applies only the requested changes** — do not regenerate the file from scratch with a new script
- Run the script to produce an updated version of the same file

### Files created earlier in this session
If you generated a file earlier in the conversation and the user asks for changes, treat it as an existing file. Find it at the path where you saved it, edit it, and don't recreate it from scratch.

### Files from previous sessions
If the user references a file that was created in a past session and it's accessible on their filesystem, apply the same principle: locate the file, edit it, don't rewrite it.

---

## After every edit

Always follow up with a brief explanation — 1 to 3 sentences is usually enough. Focus on *what* changed and *why*. This lets the user quickly verify the change is correct without having to compare the whole file themselves.

**Examples of good post-edit explanations:**

> "Changed the font size in the title from 24pt to 28pt so it stands out more from the body text."

> "Added a null check before the API call to prevent a crash when the response is empty."

> "Updated the totals formula in column D to include the new row 15 that was added."

> "Moved the navigation bar to the top of the page so it stays visible when the user scrolls."

---

## When a full rewrite IS appropriate

Rewrite the entire file only when:
- The user explicitly requests it ("desde cero", "nueva versión", "start over")
- The requested changes affect the vast majority of the file's content
- The file structure itself needs to change completely (e.g., switching from a single-page layout to a multi-section document)

In ambiguous cases, ask before rewriting: "¿Quieres que lo modifique o prefieres una versión nueva desde cero?"

---

## Summary

| Situation | Action |
|---|---|
| User asks for changes to an existing file | Edit only the affected parts |
| File was created earlier in this session | Find it and edit it, don't recreate |
| User says "fix", "update", "adjust", "add", "remove" | Edit |
| User says "nueva versión desde cero", "start over" | Full rewrite OK |
| Unsure if they want an edit or full rewrite | Ask first |
