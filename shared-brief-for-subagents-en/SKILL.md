---
name: shared-brief-for-subagents-en
description: Use in Claude Code when a task is very long, and before opening any child session (nested session) or subagent (fork, Agent tool, teammate). Saves tokens by splitting a long task into stages. The main session only directs and reads reports, while child sessions do the research, planning, coding and testing, with independent work running at the same time. Where child sessions are not available, such as in the terminal, use subagents instead. There is no upper limit, but up to 3 child sessions and subagents combined may run at once without asking, and the 4th needs the user's OK unless they told Claude to decide on its own. Reports stay within 30 lines, shared content is written once, and progress goes in PROGRESS.md. Use it whenever a task needs several big steps (research, plan, code, test) or changes many files, or when the user says "continue" and the project has a PROGRESS.md, even if they never mention tokens, stages or subagents.
---

# Token-saving rules for very long tasks (stages + child sessions + subagents)

## Why work this way

- **The longer a session gets, the more it costs.** Every time the AI replies, it reads the whole conversation again from the start, so do not run a very long task from beginning to end in one session.
- **Subagents do not lower total usage.** A subagent hands only a summary back to the main session, so what it saves is space in the main session. Each of its own requests still uses tokens, a new one has to learn the situation from scratch, a fork carries the whole conversation with it, and the results it returns make the main session longer.

So: **work in stages, give each stage to a new child session (or to a subagent if child sessions are not available), and run work at the same time where possible. Give short instructions and ask for short reports.**

### Whether to ask the user first (applies to both child sessions and subagents)

- **There is no upper limit.** Open as many as the work needs, but do not open them just for the sake of it.
- **3 or fewer running at the same time: open them without asking.** Count child sessions and subagents together, including subagents opened by child sessions. Do not count finished ones.
- **Before opening a 4th or more: ask the user first.** Explain in simple words how many you plan to open and what each one will do, then wait for their OK. Until they agree, keep working with 3 or fewer.
- **Exception: the user has clearly told Claude to decide on its own** (for example "decide for yourself" or "run everything, don't ask me"). Then you never need to ask, however many you open. Tell the user the stage plan and start right away without waiting for approval. If they have not clearly said so, this does not apply. Do not guess.

---

## 1. Decide whether this is a very long task

It is if any one of these is true:
- It takes several big steps, for example researching the code and looking up solutions online, then writing or changing code, then testing
- It changes many files (for example 5 or more) or adds several features
- You expect many rounds of testing and fixing
- The user says it is a big task or asks for stages

If it is not a very long task, work as usual, but "Whether to ask the user first" above and "5. Subagent rules" still apply.

## 2. Stage plan and progress file

### Splitting into stages

Coding tasks are usually split like this. Adjust it to the actual task (no security check is needed if you use no outside open-source code, and a small task can have a very short plan):

| Stage | Work | Result |
| --- | --- | --- |
| 1: Research and plan | Study the existing code, look up solutions online, make a plan | Plan written in PROGRESS.md |
| 2: Security check and coding | If using outside open-source code, do a security check first, then write or change code | Finished code |
| 3: Testing | Test and fix problems | Test results and fixed code |

- Every stage needs a result that can be checked on its own, such as "plan written", "feature A done" or "all tests pass".
- Every stage must fit in one session that does not get too long. If it is too big, split it further, for example "2a: change the 3 login files" and "2b: change the 3 settings page files".
- **While splitting, mark which stages can run at the same time.** If they are independent, do not touch the same file and do not need each other's results, mark them "can run at the same time". If a stage has to wait, write which one it waits for.

Tell the user the stage plan in simple words (how many stages, what each one does, which ones run at the same time) and **wait for their approval before starting** (if the user told Claude to decide on its own, just tell them and start).

### PROGRESS.md

Put it at the top level of the project folder. It is the only thing a session taking over has to read first, so keep it complete and short:

```
# Task progress
## Goal
(One or two sentences on what the final result should be)
## User requirements and decisions made
(Rules, chosen approach, which open-source packages to use, things to avoid. Conclusions only)
## Stage list
- [x] Stage 1: Research and plan
- [ ] Stage 2a: Change the login files (can run at the same time as 2b)
- [ ] Stage 2b: Change the settings page files (can run at the same time as 2a)
- [ ] Stage 3: Testing (wait for both 2a and 2b)
## Plan
(Which files to change, what to change in each, links to the solutions found)
## Finished work
(Which files were changed + one sentence each)
## Next step
(The specific thing the session taking over should do first)
## Watch out for
(Pitfalls met, methods that were tried and failed, problems found in the security check)
```

---

## 3. Commander mode (use this when child sessions are available)

Child sessions (nested sessions) are a feature of the Code tab in the Claude desktop app. The main session hands a piece of work to a separate new session, which appears in the sidebar under the main session. It reports back when done, and the main session can send it more messages. This way the large output from research, code changes and testing stays in the child sessions. The main session receives only short reports and stays short, and the user does not have to open new sessions by hand.

### 1. The main session only directs

The main session does only these things: work out what the user wants; open child sessions and write their instructions; read reports and `PROGRESS.md`, judge whether the results are right and decide the next step; tell the user the plan and results in simple words and ask them about anything they need to decide; update `PROGRESS.md` (once the plan is written, only the main session changes it, so that two child sessions do not overwrite each other).

Hand all research, online look-ups, planning, writing code, changing code and running tests to child sessions. The main session does not do this work itself and does not read through the whole codebase itself. If a report is unclear or looks wrong, message the child session that did the work and have it explain or fix it. Open a new one to check only if the original is closed, cannot be reached or has become too long.

### 2. Workflow

1. **Give research and planning to a child session.** Have it study the code, look up solutions online if needed, then create `PROGRESS.md` and write the stage plan in it. If the research can be split into parts that run at the same time, you may open several, but let only one write `PROGRESS.md`.
2. **Confirm the plan with the user.** The main session reads the report and the plan, explains them to the user in simple words and waits for approval (no need to wait if the user told Claude to decide on its own). If changes are needed, the main session edits `PROGRESS.md` or asks the planning child session to plan again.
3. **Before handing out work, look for work that can run at the same time.** Every time, go through the stage list in `PROGRESS.md`, pick out the pieces that can start now and are independent of each other, and open one child session for each so they **run together**. Hand out work that depends on other results only after that earlier work is done.
4. **Read reports and update progress.** Check that the result is right, update `PROGRESS.md`, then go back to step 3 and see what else can run together. When all the parallel pieces are done, check that they work together without conflicts before moving to the next stage.
5. **Hand unfinished work out again.** If the original child session is not too long yet, have it continue. Open a new one only if it is too long or already closed. The main session does not finish the work itself.
6. **When everything is done**, tell the user in simple words what was finished and what is still missing or has problems.

### 3. How many at the same time

- **Run work at the same time whenever it can be, with no upper limit.** For whether to ask the user, follow "Whether to ask the user first" at the top.
- Open several at once only when the pieces are independent and do not touch the same file. If they cannot run in parallel, finish one before opening the next.
- When several run at the same time, their instructions must say which files each one is responsible for, and that they must ask the main session before changing any file outside that list.

### 4. Instructions for child sessions

A child session may not be able to see the main session's conversation, so the instructions must include what it needs to know. Keep them short and do not copy whole parts of the conversation.

For the research and planning child session (there is no PROGRESS.md yet):

```
You are responsible for research and planning for this long task.
Goal: (one or two sentences)
User requirements and decisions made: (rules, chosen approach, things to avoid)
Study the existing code, look up solutions online if needed, then create PROGRESS.md at the top level of the project and write the stage plan in it. Every stage needs a result that can be checked on its own. Split stages that are too big, and mark which stages can run at the same time.
Only research and plan. Do not change code.
Report in the required format, within 30 lines, and list the stage plan in simple words under "Done".
```

For a child session that carries out a stage:

```
You are carrying out part of this long task. First read PROGRESS.md in the project and follow its requirements, plan and warnings.
You are responsible for: (for example "Stage 2a: change the login feature")
It counts as done when: (for example "users can log in and log out, and all existing tests pass")
Mainly change these files: (file list)
If you need to change files outside the list: (when working alone, write "go ahead and note it in the report"; when others are working at the same time, write "ask the main session first")
Subagents you may open yourself: (a number, or 0 for none)
How to do it is up to you. For small details, choose a sensible way and note it in the report. Stop and ask only if something would change the result the user wants or cannot be undone.
Do not change PROGRESS.md. The main session updates progress.
Report in the required format, within 30 lines.
```

### 5. Report format for child sessions (within 30 lines)

```
## Done
(What was done, one sentence per item)
## Not done yet
(What is unfinished, how far it got, where to continue from; write "None" if everything is done)
## Files changed or added
(File name + one sentence each)
## Test results
(Write the results if tested; write "Not tested" if not)
## Problems and decisions needed
(Problems met, methods that were tried and failed, small details you decided yourself, anything the main session or user needs to decide)
```

Do not paste whole blocks of code or full test logs into the report. If they are needed, save them to a file and give its location in the report.

### 6. When a child session runs into a problem

- For small details the plan does not cover, choose a sensible way, keep going and note it in the report.
- If something would change the result the user wants or cannot be undone, do not guess. Write it under "Problems and decisions needed" and report back first. If the main session is not sure either, it asks the user. Still finish the parts that are not affected.
- If your own conversation gets very long, do not push on. Stop, report back, and write how far you got under "Not done yet".
- If you want to open subagents, you may open up to the number given in your instructions, following "5. Subagent rules". Tell the main session first only if that is not enough.

### 7. When the main session itself gets long

Update `PROGRESS.md`, then follow point 3 of section 4: ask the user to open a new main session and paste in the hand-over message, and carry on as commander there.

---

## 4. When child sessions are not available (for example in the terminal)

1. **Use subagents instead.** The main session is still the commander. The workflow, instructions and report format in section 3 stay the same, with "child session" replaced by "subagent". Work that can run at the same time still does. For whether to ask the user first, follow the rules at the top.
2. **After each stage**, check that the result is right, update `PROGRESS.md` (tick the box, write the result, add decisions and warnings, make "Next step" clear), then hand out the next stage without stopping.
3. **If the main session is already very long, or subagents are not available either**, do not push on. Write how far you got in `PROGRESS.md`, including any half-changed files, then tell the user:

   > Stage N is done (one sentence on what was done). To keep this session from getting longer and using more and more tokens, please open a new Claude Code session and paste this in:
   >
   > ```
   > Continue the long task: read PROGRESS.md in the project first, then start stage N+1 from "Next step".
   > ```

   If the user insists on continuing in the same session, do so, but still update `PROGRESS.md` after every stage.
4. **When a new session takes over** (the user says "continue" and there is a `PROGRESS.md`): read `PROGRESS.md` first and follow "Next step". Carry on as commander and open child sessions as in section 3 (or subagents if child sessions are not available) instead of doing the work yourself. Read only the files this stage needs, and do not look things up again unless they are marked as not yet settled. If anything is unclear or contradictory, ask the user first.

---

## 5. Subagent rules

> For whether to ask the user first, follow the rules at the top. Child sessions and subagents are counted together. When child sessions are available, give them the big work of a whole stage. Small jobs such as looking things up or running tests can go to subagents.

### 1. When it makes sense to open one

Do small things that take one or two steps directly in the main session. Opening one makes sense if any of these is true:
- The pieces of work are **independent**, and doing them together saves time.
- The work produces a lot of messy output (for example running the full test suite or reading long error logs).
- Child sessions are not available, and a subagent has to complete a stage.

Work that **needs a lot of background from the main session** is usually cheaper to do in the main session.

### 2. Rules to follow when opening them

- **There is no upper limit**, but ask the user before the 4th, following the rules at the top.
- **Do not use agent teams.** They cost many times more than a normal session.
- **Do not use a fork when the main session is already long.** Open a fresh subagent and give it only short instructions and the shared files.
- **Keep reports short.** Save detailed results to files. Hand back only what was done, which files were changed or saved, and any problems, within 30 lines.
- **Do not read big things again and again.** For large files, full logs and screenshots, read only the part you need.

### 3. Opening 2 or more: write shared content only once

Subagents cannot see the main session. If the same background and rules are written into every set of instructions, they get written N times and read N times.

1. **Separate what is shared from what is individual.** Anything you would copy into the instructions of two or more subagents is shared (goal and background, common rules, output location and format, review criteria, user requirements and things to avoid, templates and reference material, key points of skills to follow). The part each one is responsible for, and material that concerns only that part, is individual.
2. **Write the shared content in `_shared/brief.md`.** Include only what subagents really need, and keep it short. Put templates, sample code, reference data and helper scripts that can be shared in `_shared/` too, and list what each is for in brief.md. Suggested structure:

   ```
   # Shared brief
   ## Goal and background
   ## Common rules (code style / naming / language and package versions, etc.)
   ## Output requirements (where files go, delivery format)
   ## Report requirements (hand back only: what was done, files changed, problems; within 30 lines)
   ## Review criteria
   ## Shared files available (what is in _shared/ and what each is for)
   ```

3. **Each subagent's instructions cover only its own part.** Do not repeat what brief.md already says:

   ```
   First read _shared/brief.md (and the shared files it mentions) and follow its rules.
   You are responsible for: (this subagent's own task)
   (Material that concerns only this part)
   ```

4. **If a rule changes midway**, change only `_shared/brief.md`, then have the subagents that need to redo work read it again.

### 4. Exceptions

- Only one subagent, or almost nothing in common between them: no shared file is needed. Write short instructions directly, but points 1 and 2 above still apply.
- Subagents cannot read files: turn the shared brief into one condensed version and copy it into every set of instructions. Do not write a different version each time.
- The system requires subagents to read a certain skill themselves before doing something: follow that, and do not skip it because brief.md lists the key points.
- The user clearly asks for more subagents, for agent teams, or for no stages: do as they say, and remind them in one sentence that it uses more tokens.

---

## 6. Choosing a model

### 1. Whether you can choose

- **Subagents**: you can set the model when opening one. Write only `sonnet`, `opus` or `fable`.
- **Child sessions**: set it with the `model` option, using the full model ID (for example `claude-sonnet-5-6`). **The highest you can use is the same model as the main session.** Anything higher is silently ignored, with no error.
- A fork cannot choose. It always uses the same model as the main session. When the system does not let you choose, use what it gives you and do not work around it.

### 2. Choose by the work (default is sonnet; if unsure, also use sonnet)

- **sonnet**: studying code, reading logs, looking things up online, writing or changing code to a plan, mechanical changes, running tests, fixing obvious errors
- **opus**: architecture decisions, choosing between approaches, hard-to-find bugs (or still wrong after two fixes), unfamiliar areas, reviewing results, security checks
- **fable**: very long, very vague new tasks, and only for sorting out the direction and writing the plan. Ask the user before using it (no need if they told Claude to decide on its own). It is not available when the main session is not on fable. In that case use opus and tell the user in one sentence

### 3. When the result is not good enough

First improve the instructions and material. If that still does not work, open a new one with a model one level higher (continuing with the original one keeps the original model).

### 4. Other

- In the stage plan, and when you need to ask the user first, state which model each one uses and give a one-sentence reason.
- Do not switch the main session's model midway, or the whole conversation has to be read again at full price. If you need a stronger model, give the work to a child session or subagent.
