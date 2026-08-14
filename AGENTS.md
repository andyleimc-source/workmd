# AGENTS.md — 非 Claude 的 AI CLI 在本项目的入口(薄壳)

> **单一真相源 = `./CLAUDE.md`**(项目规则正本:目录结构/命名/归档/落盘全在那)。本文件不复制内容,只定角色和差异。
> Gemini 系若只认 `GEMINI.md`,本仓库已把它 symlink 到本文件,内容一致。

## 第一步:完整读 `./CLAUDE.md`

项目定义(一切皆项目 / 任务挂项目下 / `P00-misc` 兜底 / `archive/` 镜像归档)、命名规范、落盘规则全在那里,以它为准。

## Skill:你多半是**有**的,别自我设限

agy(Antigravity/Gemini)和 codex 都有 skill 机制,只是找的目录不一样:

| CLI | 项目级 skill 放哪 |
|---|---|
| Claude Code | `.claude/skills/<名>/SKILL.md` |
| agy / codex | `.agents/skills/<名>/SKILL.md` |

同一批 skill 想让两边都读到,**用软链镜像,别复制**——复制等于开第二个真相源,
改完那边这边不报错也不同步。仓库根目录跑一次就行:

```bash
mkdir -p .agents/skills
for p in .claude/skills/*; do ln -sfn "../../$p" ".agents/skills/$(basename "$p")"; done
```

⚠⚠ **agy 在 `-p`(非交互/print)模式下没有工作区**,默认落在它自己的 scratch 目录里,
读不到本文件、也读不到 `.agents/skills/`,**整轮空转还不报错**。非交互调用必须带
`--add-dir <项目绝对路径>`。codex 没这个问题(`codex exec` 认当前目录)。

## 忽略清单(Claude Code 专属机制,你执行不了,跳过即可)

读到这些时别假装能做:

- **子代理**(`archive-auditor` 等 Agent 委派)
- **跨会话喊话**(Claude 的 `SendMessage`)。要把消息递给「正在做那件事的另一个会话」时,
  你没有这条路——落到文件里,让下次进那个项目的人自然看见,别自己发明通知方式。
- **hook 你多半也有**(agy、codex 都有 `SessionStart`/`PreToolUse`/`PostToolUse`),
  但配置在各自的目录里,本仓库只配了 Claude 那份。所以归档提醒、自动快照 commit
  这些**在你这儿不会自动发生**——**干完活要自己记得 commit**,没有安全网兜你。
- **MCP 工具**(邮件、浏览器、云服务):各家凭证链不通用,可能有也可能没有。
  判据只有一个——你的工具列表里到底有没有。有就用,没有就说没有,别假装调得到。

## 照做清单(与 Claude 同一标准)

- 建新任务走 `scripts/new-task.sh <slug> [P0X]`;建项目走 `scripts/new-project.sh <slug>`。**别手动建目录、别自己编编号。**
- 任务只挂项目下,零散杂事挂 `P00-misc`
- 归档走 `scripts/finish-task.sh` / `finish-project.sh`(后者**只在用户明确确认收尾后**跑)
- **项目永不自动建、永不自动归档**(这两件重决策必须用户点头);**任务可按门槛自动建**——信号足(明确目标+多步+跨会话+有产出物 ≥3 且归属清楚)就替用户建,临界/归属不清就问一句,纯问答小改不建;**凡自动落盘必当场说明去向**(「我落成 T0X / 挂到 P0X 了」),绝不闷声建。判断细则同 CLAUDE.md §三。
- **commit**:改完直接 commit(push 手动);message 前缀用 `[T0X]`/`[P0X]`
- 不确定直说不确定,不要猜
- 建议在 commit 结尾署名,让人分得清哪些是你写的:
  ```
  Co-Authored-By: <你的名字> <noreply@agent>
  ```

## 可选加装件

若本仓库启用了 `extras/driver-builder/`(双 AI 分工套件),你可能被派为**施工方**:被 `worker-do.sh` 调起、当前目录在 `.worktrees/<卡号>/` 里 → **只看 `WORKER.md` + 你那张任务卡**,本文件其余部分与你无关。详见 `extras/README.md`。
