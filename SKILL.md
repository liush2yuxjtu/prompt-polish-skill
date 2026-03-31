---
name: prompt-polish
description: Transform vague prompts into structured Goal · Context · Constraints · Done-When format
---

# prompt-polish

将模糊、零散的想法转化为结构清晰的 Prompt。

## 安装地址

```
~/.claude/skills/prompt-polish/
```

或者通过 Claude Code 命令行：

```bash
# 克隆到本地 skills 目录
git clone https://github.com/liush2yuxjtu/prompt-polish-skill.git ~/.claude/skills/prompt-polish
```

## 核心框架

### Goal
**你要达成什么？** 具体的目标状态是什么？

### Context
**背景信息** — 文件路径、相关工具、已知约束、受众是谁

### Constraints
**限制条件** — 格式要求、风格限制、安全边界、技术栈偏好

### Done-When
**完成标准** — 如何衡量成功？可验证的完成条件

## 使用方式

当你说"polish this"、"improve my prompt"、"make this clearer"、或发送一个模糊指令时，激活此 Skill。

## 改写原则

1. **提取真实意图** — 理解你真正想达成什么，不是字面改写
2. **增加具体性** — 补充缺失的上下文、约束条件和成功标准
3. **保留原始语气** — 保持你的表达风格，只让结构更清晰
4. **设定可验证标准** — Done-When 必须可衡量、可验证

## 输出格式

```
**Goal:**
[清晰陈述要达成什么]

**Context:**
[相关背景、文件、工具、约束]

**Constraints:**
[格式、风格、安全等要求]

**Done When:**
[如何衡量成功 — 客观的完成标准]
```

## 示例

**输入：** "帮我优化一下这个代码"

**输出：**
```
**Goal:** 优化 API 响应时间，P99 从 800ms 降至 200ms 以下

**Context:** Node.js Express 服务，POST /api/search 端点，使用 Sequelize ORM

**Constraints:**
- 不修改数据库表结构
- 保持现有接口返回值不变
- 优先优化 N+1 查询问题

**Done When:**
- 用 k6 压测验证：P99 < 200ms
- 现有测试全部通过
```

## 安装目录

```
~/.claude/skills/prompt-polish/SKILL.md
```

## 相关链接

- GitHub: https://github.com/liush2yuxjtu/prompt-polish-skill
- 在线演示: https://liush2yuxjtu.github.io/gitee-fork-my-life-research/sharing-html/skills-showcase/prompt-polish-showcase/index.html
