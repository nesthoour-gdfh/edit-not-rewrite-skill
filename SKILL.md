---
name: edit-not-rewrite
description: >
  Ensures Claude always edits existing files with targeted changes instead of rewriting them from scratch when modifications are requested. Applies to ALL file types: code, HTML, CSS, JavaScript, Python, Word (.docx), Excel (.xlsx), PowerPoint (.pptx), PDFs, config files, scripts, and any other file. Use this skill whenever the user asks to fix, update, adjust, correct, add to, remove from, or improve any file that already exists or was created earlier in the session. After each change, Claude briefly explains what was changed and why. Only rewrite the full file when the user explicitly requests a completely new version from scratch.
---

## Purpose

When a file already exists and modifications are requested, make targeted edits rather than regenerating it entirely. Rewriting a whole file wastes time, can introduce regressions, and makes it hard for the user to see what changed.

---

## Core rule: Edit, don't rewrite

1. Locate the specific sections that need to change
2. Apply only those changes
3. Briefly explain what you changed and why

Only rewrite when the user explicitly says: "desde cero", "start over", "rewrite it completely".

---

## File types

### Text files (code, HTML, CSS, JS, Python, Markdown, JSON, YAML)
Use the Edit tool with precise old_string to new_string replacements.

### Binary files (Word, Excel, PowerPoint, PDF)
Open the existing file with the appropriate library and apply only the requested changes. Do not regenerate from scratch.

### Files from this or previous sessions
Find the file at its saved path, edit it, don't recreate it.

---

## After every edit

Give a 1-3 sentence explanation of what changed and why.

---

## When full rewrite is OK

- User explicitly requests it ("desde cero", "nueva version", "start over")
- Changes affect the vast majority of the file
- File structure needs to change completely

When unsure, ask: "Quieres modificarlo o prefieres una version nueva desde cero?"

---

## Summary

| Situation | Action |
|---|---|
| User asks for changes to existing file | Edit only affected parts |
| File created earlier in session | Find and edit, don't recreate |
| "fix", "update", "adjust", "add", "remove" | Edit |
| "nueva version desde cero", "start over" | Full rewrite OK |
| Unsure | Ask first |
