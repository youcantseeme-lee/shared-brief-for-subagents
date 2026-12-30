# Token-saving rules for very long tasks (Claude Code Skill)

[简体中文](README.md) | English

Use fewer tokens when Claude works on big tasks. The main session only directs, the work is handed out in stages, and progress is written down, so you can switch to a new session at any time and carry on.

## What problem it solves

- The longer a session gets, the more it costs, because the AI reads the whole conversation again every time it replies.
- Opening more subagents does not always save tokens. They use tokens too.

## How it works

1. **Stages first**: a big task is split into parts, and parts that can run at the same time are marked. You see the plan first, and work starts only after you agree.
2. **The main session is the commander**: research, coding and testing go to child sessions, independent work runs together, and each report stays within 30 lines.
3. **Progress goes in PROGRESS.md**: a new session reads this one file and carries on.
4. **The work decides how many to open**: up to 3 child sessions and subagents combined can run at once without asking. From the 4th on, it asks you first, unless you say "decide for yourself". Shared instructions are written only once.
5. **The model fits the work**: cheaper models for ordinary work, expensive ones only for hard work.

## Install

1. Download this project.
2. Put the `shared-brief-for-subagents-en` folder in `~/.claude/skills/`.
3. Restart Claude Code.

Install only one language version. With both installed, they do the same job twice.

## Use

Give Claude tasks as usual. It turns on by itself when a task is big. You can also type:

```
/shared-brief-for-subagents-en Help me ...
```

## Notes

- Child sessions are only available in the Code tab of the Claude desktop app. Without them (for example in the terminal), it uses subagents instead.
- This is a translation of the Chinese version, which I use myself all the time. It works well for me, but I have not measured exactly how much it saves. You don't need it for small tasks.

## License

[MIT](LICENSE). Free to use, change and share. Please keep the license notice.
