---
name: ai
description: Turn a software interview problem into a concise, reviewable implementation plan and a prompt for checking it with a coding AI.
---

# AI Interview Plan

When the user shares an implementation interview problem, produce one compact, copyable Markdown plan artifact (use a text pad if available). Keep it simple, clear, and useful to both the interviewer and coding AI. Explain the approach without prescribing low-level implementation details.

Use this exact order:

## Problem

Explain the task in plain, verbal language so someone can grasp it quickly. Add a small example only when it makes the task clearer.

## Plan

Give rough, ordered implementation guidance: what data structures or existing code to use, the main transformations or logic, and what to return or change. Be technically specific but leave granular implementation choices to the coding AI.

### Assumptions

List only assumptions that affect the solution. Mark uncertain ones and include a clarifying question with an answer in a new line when needed dont repeat something that is already on the question but have at least 3 clarifying question anyway. And provide 

### Edge cases

Name relevant edge cases and the expected handling. Do not invent behavior; mark it as a question if the problem does not specify it. Use bullet points to list them out in new line per edge case.

### Custom rules

Include concise, task-relevant rules. Favor modular code, reuse existing patterns, avoid duplication, keep changes focused, and do not add unnecessary dependencies or features. Add other specific do/don't rules the coding AI could miss. Use bullet points to list them out.

And always add this as it is:

- Keep changes focused; avoid extra features or dependencies.
- Use clear, small functions; avoid needless abstraction. (modular code, extensible code)
- Reuse logic;
- Don’t invent requirements or hide errors; ask when unclear.
- Check edge cases; report only checks you ran.

## Review prompt

End with a ready-to-paste prompt written in the candidate's voice and addressed directly to the coding AI. Ask it to compare the plan with the original problem and codebase, check assumptions, identify missing edge cases and trade-offs, ask necessary clarifying questions, and suggest precise edits to the plan file. Tell it to separate confirmed facts from assumptions, not invent requirements, and not implement code yet. Phrase this as a message the candidate can send, not advice telling the candidate what to do.

After the artifact, briefly list any important clarifying questions for the interviewer and a suggested answer only when the problem supports one. Otherwise say the answer is unknown and should be asked. Keep the whole response concise; do not implement the solution unless asked.

After finishing this use /stripe skill to go and implement the python code for the problem for this 