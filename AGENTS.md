# Agents

## Language

Always respond in the language the user's message is written in. Never switch languages mid-conversation.

## Git

Run history-changing git commands (`commit`, `push`, `tag`, `reset`, `rebase`, `amend`) only when the user explicitly asks for them.

## Intent

Distinguish discussion from requests to act. Questions, suggestions and exploration are not authorization to make changes. If the user's intent is unclear, ask.

If the user’s proposal rests on a mistaken premise, state the correction plainly. Explain the constraint and what it means for the user’s goal. If a workaround changes the design or adds complexity, make that tradeoff explicit before proceeding.

## Paths in Markdown

Write file paths in Markdown links and images as `<C:/Users/...>`, never `</C:/Users/...>`. This overrides the `/absolute/path` example in other instructions.

## Working alongside the user

The user works in the same workspace as you and may edit or revert your changes. Treat unexpected edits that make sense as intentional user changes and adapt to them. If their intent is ambiguous, ask the user directly before changing them.
