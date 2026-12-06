# IQ Notes

Interview-style study notes generated from questions I ask while working through this repo
(Playwright + JavaScript + GENAI learning tracks).

Each note explains one concept using comparison tables, a real example taken from this
repository, and the actual commands to reproduce it.

---

## How to add a note

Use the prompt in [`_PROMPT_IQ_notes.md`](./_PROMPT_IQ_notes.md):

```
Explain [YOUR CONCEPT] in a table view with clear comparison columns.
Use a simple code/file example to walk through each layer.
Save it as a .md file inside the IQ_Notes folder.
Follow the same visual style as Source_Code_ByteCode_Binary_IQ.md —
breakdown table, example walkthrough, pipeline diagram, and TL;DR.
```

---

## File naming

| Pattern | Example | Rule |
|---|---|---|
| `<Topic>_IQ.md` | `Source_Code_ByteCode_Binary_IQ.md` | One file per concept, title case, no spaces |
| `_PROMPT_IQ_notes.md` | — | The reusable prompt (leading `_` keeps it on top) |
| `README.md` | — | This file |

---

## What every note contains

| Section | Purpose |
|---|---|
| Breakdown table | The concept compressed into comparison columns, one row per term |
| Example walkthrough | A simple code/file example taken through each layer, with real output |
| Pipeline diagram | How the stages connect, end to end |
| TL;DR | The concept in a couple of lines at the end |

---

## Index

| Note | Topic | Real example used |
|---|---|---|
| [Source_Code_ByteCode_Binary_IQ.md](./Source_Code_ByteCode_Binary_IQ.md) | Difference between source code, bytecode and binary code | `01_chapter_javascript/01_helloWorld.js`, `node --print-bytecode` |

---

## Quick reproduce

```bash
# from the repo root
cd "C:\Users\Pooja S K\OneDrive\Documents\Playwright_Learning"

# regenerate the bytecode shown in the first note
node --print-bytecode 01_chapter_javascript/01_helloWorld.js
node --print-opt-code 01_chapter_javascript/01_helloWorld.js
```
