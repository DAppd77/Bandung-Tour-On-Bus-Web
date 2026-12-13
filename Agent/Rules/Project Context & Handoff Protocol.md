# Project Context & Handoff Protocol

## 1. Pre-Task Context Sync
Before writing or editing any code, read these project files in order:
1. `docs/01-BRIEF.md` — Project goals, content scope, and assignment requirements.
2. `docs/02-ARCHITECTURE.md` — Tech stack, folder structure, design tokens, and naming rules.
3. `docs/03-SPRINT-BOARD.md` — Active tasks for the current session.
4. `docs/04-HANDOFF-LOG.md` — Read the most recent entry to see what changed last session.

## 2. Execution Guardrails
- Focus strictly on unchecked (`[ ]`) tasks listed under **Current Sprint** in `docs/03-SPRINT-BOARD.md`.
- Follow the folder structure, styling conventions, and visual direction defined in `docs/02-ARCHITECTURE.md`.
- If any specification is blank (`[TO BE DEFINED]`) or ambiguous, stop and ask for clarification instead of guessing.

## 3. Post-Task Handoff Update
After completing the requested tasks and verifying there are no build or syntax errors:
1. Update `docs/03-SPRINT-BOARD.md` by changing completed tasks from `[ ]` to `[x]`.
2. Append a new timestamped section to the top of `docs/04-HANDOFF-LOG.md` using this exact format:

### [YYYY-MM-DD HH:MM] — Session Summary
- **Completed:** (1–2 bullets on features/sections built)
- **Files Touched:** (exact file paths created or modified)
- **Visual Check Needed:** (what to inspect in the browser preview)
- **Open Issues / Next Up:** (any bugs, placeholders, or next sprint items)

3. End your chat reply with a concise 5-line recap that I can copy-paste back to my planning assistant.