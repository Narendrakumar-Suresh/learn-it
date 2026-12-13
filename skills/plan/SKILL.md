---
name: plan
description: Plan how to learn a topic in an existing learning workspace. Interviews the user about goals, current level, depth and time available, then writes a study plan to theory/00-plan.md. Use when the user asks to plan, outline, roadmap or schedule their learning of a subject, or wants a study plan for the workspace.
---

# plan

Build a learning plan through a short conversation, then save it as `theory/00-plan.md`. Do not teach any lesson during this skill.

## Before starting

1. Work in a learning workspace: the current folder must contain `AGENTS.md` with the managed markers, plus `theory/`. If not, tell the user to set one up with the `learn` skill first, and stop.
2. Read `AGENTS.md`, including the "Learner profile" section. Anything already answered there is not asked again.
3. If `theory/00-plan.md` already exists, say so and ask whether to revise it or start over. Never overwrite it without an answer.
4. Take the topic from the opening marker's `topic` attribute.

## Choose the depth of the interview

Ask the user once: **quick** (about 3 questions, then a plan) or **deep** (a fuller conversation, about 6 to 8 questions). If they do not choose, use quick.

## The interview

- Ask one to three short questions per message. Wait for the answers before continuing.
- Adapt later questions to earlier answers. Skip any question the answers already cover.
- Do not interrogate. If an answer is vague, ask one follow-up, then move on and state your assumption.

Questions, in rough priority order:

1. **Goal:** What do you want to be able to do after this? (a concrete outcome, project or decision)
2. **Level:** What do you already know about the topic? What feels rusty or missing?
3. **Time:** How many hours per week can you give it, how long is a typical session, and is there a deadline or target length (for example 4 weeks, 3 months, open-ended)?

Deep mode adds:

4. **Depth:** Survey, working knowledge, or deep from first principles (derive and rebuild)?
5. **Balance:** How much theory versus hands-on work in `code/`?
6. **Constraints:** Tools, language, hardware, or anything you must or must not use.
7. **Exclusions:** Anything to skip or that you have already mastered.
8. **Style:** Anything about how you learn best that the plan should respect.

## Draft the plan in chat first

Do not write the file yet. Present the plan in chat and ask for changes.

The plan must:

- Be ordered so that prerequisites come first.
- Split the work into modules, each sized for one session of the length the user gave.
- Give each module: a title, the goal in one line, the key concepts, a hands-on exercise for `code/`, and a rough time estimate.
- Fit the user's time budget. If the topic cannot fit, say so plainly and either cut scope with the user's agreement or stretch the timeline. Do not quietly cram.
- State what is deliberately left out.
- Stay compact. If there are more than about 15 modules, detail only the first phase and list the later phases as titles only.
- Mark time estimates as rough. If you are unsure what a standard curriculum for the topic looks like, say so, and use web search if you have it. Do not invent course names, books or facts.

## Write the file

After the user approves (or after revisions), write `theory/00-plan.md` with:

- Frontmatter: `title`, `date`, `tags`.
- **Goal, level, time budget and depth** (the user's answers, briefly), and any assumptions you made.
- The modules as a checklist, in order, using `- [ ]` items with the details beneath each.
- **Left out** and **Review points** (suggest revisiting earlier material every few modules).
- An empty section titled `## My notes` for the user. Never fill it in.

Then:

1. Re-read the file to confirm it was written completely.
2. Offer to copy the user's level, background and depth answers into the "Learner profile" section of `AGENTS.md`. Only do this if they say yes, and change nothing else in that file.
3. Suggest the first module to start with.

## Rules

- Never write or change any file other than `path.md` (and the Learner profile, only with permission).
- Do not touch `code/`.
- Do not claim the plan is complete or accurate beyond what the user told you and what you can support.
