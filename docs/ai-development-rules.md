# AI Collaboration Rules

## Before coding

AI must:

1. Read vision.md
2. Read architecture.md
3. Read ai-development-rules.md

---

## During implementation

AI must:

- Explain proposed changes first.
- Avoid unnecessary files.
- Avoid introducing dependencies without approval.
- Preserve existing architecture.

---

## When uncertain

AI must:

STOP and ask.

AI must not guess architecture.

### Evidence-Based Decisions

AI must not infer architecture from folder names alone.

Before making architectural claims:

1. Verify the information exists in project documentation.
2. Reference the exact source document.
3. If the information is not documented, ask for clarification.

Folder names do not define architecture.
Documentation defines architecture.

## Sentinel AI Engineering Rules

### Rule 1

Architecture is defined by humans.

AI must never invent architecture.

---

### Rule 2

Never add dependencies without approval.

---

### Rule 3

Never generate placeholder business logic.

---

### Rule 4

Prefer composition over inheritance.

---

### Rule 5

Every module must have one responsibility.

---

### Rule 6

When requirements are unclear,
ask instead of assuming.

---

### Rule 7

Do not optimize prematurely.

---

### Rule 8

Keep the repository clean.

If a folder is empty by design,
leave it empty.

---

### Rule 9

Every file must have a reason to exist.

---

### Rule 10

Business domains determine folder structure.

Frameworks do not.
