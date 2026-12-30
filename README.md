# 超长任务省 token 规则（Claude Code Skill）

简体中文 | [English](README.en.md)

让 Claude 做大任务时少烧 token：主会话只当指挥官，活分段交出去做，进度写下来，随时能换新会话接着做。

> A Claude Code skill (in Simplified Chinese) that saves tokens on long tasks: the main session only directs, work is done in stages by child sessions, and progress is kept in one hand-over file.

## 它解决什么问题

- 会话越长越贵，因为 AI 每回一次话，都要把整段对话从头再读一遍。
- 分身（subagent）开越多不一定越省，它们自己也会用掉 token。

## 它怎么做

1. **先分阶段**：大任务拆成几段，标出哪些能同时做，计划先给你看，你同意才开工。
2. **主会话当指挥官**：调查、写代码、测试交给子会话，互相独立的一起做，每份报告 30 行以内。
3. **进度写进 PROGRESS.md**：换新会话，读这一个文件就能接着做。
4. **开几个由工作决定**：子会话和分身同时加起来 3 个以内直接开，第 4 个起先问你；你说“你自主决定”就不用问。共用的说明只写一次。
5. **按工作选模型**：普通的活用便宜的，难的才用贵的。

## 怎么安装

1. 下载这个项目。
2. 把 `shared-brief-for-subagents` 文件夹放进 `~/.claude/skills/`。
3. 重新打开 Claude Code。

## 怎么用

照平常交代任务就好，任务大的时候它会自己启用。也可以直接打：

```
/shared-brief-for-subagents 帮我做……
```

## 说明

- 子会话要在 Claude 电脑版的 Code 分页才有。没有的话（例如在终端机），它会改用分身来做。
- 我自己一直在用，效果不错，只是没有量过具体省多少。小任务用不着它。

## 许可

[MIT](LICENSE)：可以免费用、可以改、可以转发，保留许可说明就好。
