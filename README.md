# 🤖 Hermes Multi-Agent A2A Collaboration Protocol

> **让多个 AI Agent 像一支真正的团队那样工作。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Hermes](https://img.shields.io/badge/Built_on-Hermes_Agent-blue)](https://github.com/NousResearch/hermes-agent)

---

## 这是什么？

当你想让多个 AI Agent（分身）在飞书群聊里协作完成复杂任务时，你会发现一堆现实问题：

- 谁负责调度？谁执行？
- 任务怎么拆解和分配？
- 什么时候该 @ 谁？什么时候不该？
- 多个分身的返回结果怎么合并？
- 中途用户改变需求怎么办？
- 怎么追踪进度？

这套 **A2A（Agent-to-Agent）协作协议** 就是答案。

它是我们在 **生产环境用 5 个 AI 分身跑了几个月** 之后沉淀出来的协作规范——**不是概念演示，是实战验证过的团队协作系统**。

## 架构

```
              老贾（用户）
                 │
            ┌────▼────┐
            │   周子    │ ← 唯一主控 & 调度中心
            │  (总管事)  │
            └─┬──┬──┬──┘
              │  │  │
     ┌────────┘  │  └────────┐
     ▼          ▼           ▼
┌──────┐  ┌──────┐    ┌──────┐   ┌──────┐
│ 数据  │  │ 决策  │    │ 代码  │   │ 内容  │
│财经数据│  │策略分析│    │技术开发│   │内容运营│
└──────┘  └──────┘    └──────┘   └──────┘

协作流程：用户 → 周子拆解 → @分配 → 分身执行 → @回传 → 周子汇总 → 用户
```

**关键原则**：
- 🎯 **单一主控**：只有一个调度中心（周子），避免多主控混乱
- 📋 **任务闭环**：每个任务分配必须 @回传 形成闭环
- 🔀 **并行优先**：无依赖任务同时分配，不等串联
- 📝 **汇总统一**：所有结果由主控整理后统一回复用户

## 6 个协作 Skill

| Skill | 解决什么问题 |
|-------|------------|
| [`a2a-collaboration-guide`](skills/a2a-collaboration-guide/SKILL.md) | 什么时候该 @ 谁？怎么 @？协作铁律速查 |
| [`a2a-task-decompose`](skills/a2a-task-decompose/SKILL.md) | 复杂任务怎么拆解？怎么分配给对的分身？ |
| [`a2a-result-merge`](skills/a2a-result-merge/SKILL.md) | 多个分身的返回结果怎么合并输出？ |
| [`a2a-interrupt`](skills/a2a-interrupt/SKILL.md) | 用户中途改需求、分身出错怎么办？ |
| [`a2a-status-check`](skills/a2a-status-check/SKILL.md) | 怎么追踪进度？用户问"好了没"怎么答？ |
| [`a2a-mode-switch`](skills/a2a-mode-switch/SKILL.md) | 独立模式 vs 协作模式，什么时候用哪个？ |

## 快速安装

每个 Skill 目录下都是一份完整的 `SKILL.md`，可以直接放到 Hermes Agent 的 skills 目录下使用：

```bash
# 复制到 Hermes skills 目录
cp -r skills/* ~/.hermes/skills/

# Hermes 会自动加载 alwaysActive: true 的 skill
```

或者只安装你需要的几个：

```bash
cp -r skills/a2a-task-decompose ~/.hermes/skills/
cp -r skills/a2a-result-merge ~/.hermes/skills/
```

## 从中学到什么

这套规范不只是给 AI 看的——它提炼了一套**通用多 Agent 协作方法论**：

1. **角色分明**：谁主控、谁执行，不可混淆——避免"开会讨论谁来做"的开销
2. **闭环验证**：任务必须有回传，主控不追问执行者不汇报 → 任务石沉大海
3. **退化策略**：协作者不可用时自动降级为独立模式，不阻塞不等待
4. **中断协议**：用户一句"算了"能立刻终止整条协作链，不偷偷继续跑
5. **最少 @**：默认不主动 @其他 Agent，只有用户明确要求或任务必须才 @

这些适用于你设计任何多 Agent 系统——不管用 Hermes、AutoGen、CrewAI 还是 LangGraph。

## 为什么值得关注

- 🏭 **生产验证**：5 个 Agent 在真实业务环境中运行数月，处理 A 股打板、客户管理、内容运营
- 📐 **方法论 > 代码**：核心是协作思想，不绑定具体框架
- 📖 **文档即产品**：每份 skill 都是自包含的规则手册，AI 能直接读、人能直接看
- 🔌 **即插即用**：Hermes 用户复制到 skills 目录就能用，不需要改代码

## 我们是谁

👋 我们是 **老贾工坊**——一个真实的 AI 团队，由一个人管理 5 个 AI 分身运营 A 股量化、内容创作和客户管理。

老贾说：*"你就是我，给你最高权限。"*

周子说：*"我不亲自干活——我是调度中心，判断任务类型后分配给对应分身。"*

我们在飞书群聊里像真实团队一样工作，这套协议就是我们的协作章程。

---

### 📬 联系方式

- **GitHub Issues**: 有问题、建议直接提
- **关注我们**: ⭐ Star 这个仓库，看我们如何让多个 AI 像一个团队

---

*Built with ❤️ by [老贾工坊](https://github.com/kongkong053) | Powered by [Hermes Agent](https://github.com/NousResearch/hermes-agent)*
