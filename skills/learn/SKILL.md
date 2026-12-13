 ---
name: learn
description: Set up a learning workspace for a subject (creates AGENTS.md, theory/ and code/), or update the managed tutor prompt in an existing learning workspace. Use when the user asks to start, set up or create a learning workspace or study folder for a topic, or to update, refresh or upgrade their learning prompt or tutor rules.
---

# learn

This skill does two things: **setup** and **update**. Nothing else. It never creates progress files, tracking files or git repositories.

The template lives at `templates/AGENTS.md`, relative to the folder that contains this SKILL.md file. Always read it from there. Copy it exactly. Do not summarize, reword, reorder or "improve" it. The only change you make is replacing the placeholder `{{TOPIC}}`.

## Setup

Use when the user wants a new learning workspace.

1. Get the topic (for example "Machine Learning"). If the user has not said, ask one short question. Do not guess.
2. Choose the folder name: the name the user gave, otherwise the topic in lowercase-kebab-case (for example `machine-learning`). Create it in the current directory.
3. If the folder already exists, stop and tell the user. Do not overwrite or merge anything.
4. Create exactly these items inside it:
   - `AGENTS.md`: the full contents of `templates/AGENTS.md`, with every occurrence of `{{TOPIC}}` replaced by the topic. This includes the `topic="..."` attribute in the opening marker comment.
   - `theory/` containing an empty `.gitkeep` file
   - `code/` containing an empty `.gitkeep` file
5. Create nothing else.
6. Tell the user what was created. Remind them to fill in the "Learner profile" section at the bottom of `AGENTS.md`, then open the folder in OpenCode.

## Update

Use when the user wants the tutor prompt in an existing workspace refreshed from the template.

1. Work in the folder that contains the workspace's `AGENTS.md`. If it is not the current directory, ask which folder.
2. Read `AGENTS.md`. It must contain both an opening marker `<!-- managed:start topic="..." -->` and a closing marker `<!-- managed:end -->`. If either is missing, stop, say so, and change nothing.
3. Read the topic from the `topic` attribute of the opening marker.
4. Take the managed block from `templates/AGENTS.md`: everything from its opening marker through its closing marker, inclusive. Replace `{{TOPIC}}` with the topic read in step 3.
5. In the workspace's `AGENTS.md`, replace everything from the opening marker through the closing marker, inclusive, with that block.
6. Leave everything outside the markers exactly as it was, including the user's "My additions" and "Learner profile" sections. Do not touch any other file.
7. Tell the user whether anything changed. If the new block is identical to the old one, say so.

## Rules

- Never modify, delete or overwrite any file the user wrote, except the managed block during an update.
- Do not add files or folders beyond those listed in Setup.
- Do not claim that setup or update succeeded until you have checked the result: list the created folder, or re-read `AGENTS.md` and confirm the markers are intact and no `{{TOPIC}}` remains.
