---
name: writing-documentation
description: Write or edit human-facing documentation and READMEs.
---

If you're writing in markdown, invoke the `writing-markdown` skill.

Leave human-facing docs unchanged during implementation unless the user requests a docs change or the change makes an existing instruction materially wrong. In the second case, make the smallest correction that restores truth.

If you think new documentation is needed, ask the user directly for approaval.

Describe how things work today. Use familiar headings and put information where readers expect to find it. Use steps for procedures and bullets for facts readers need to scan.

Prefer structured, scannable documentation over lengthy prose. Keep paragraphs short and use them only when necessary.

Compactness means less reading effort, not fewer lines. Cut filler, repetition, and out-of-scope detail. Never merge separate items to save space. Prefer short lines: give distinct fields, steps, rules, and options their own bullets or headings so readers can scan them.

Diagrams, lists, examples, and visual information always beats prose.

Brief beats thorough. A document is useless if it's too long or too detailed for a human to want to read it. Something is often best documented if it omits most things.

Edits must be earned. Your work is always less important than what you think it is. Don't grow a document for no reason, prove your edit adds value to the document instead of taking away.

Understand scope. Some documents cover a certain thing or area, in a certain format or structure, don't add to it if it doesn't fit.

## READMEs at repo root

Keep the README focused on the project's purpose and the steps readers need to get started. Link to existing detailed guides when readers need more.

Before editing a README, identify the requested change it satisfies or the existing instruction it repairs. If it doesn't fit in the README, don't write it.
