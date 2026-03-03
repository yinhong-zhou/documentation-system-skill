**中文** | [English](README.md)

# Documentation System — Cursor Agent Skill

一个 [Cursor](https://cursor.com) Agent Skill，在项目中执行三层文档体系。每次代码变更后，Agent 自动检查哪些文档需要更新，并为每一层使用正确的写作风格。

## 三层文档体系

| 层级 | 目录 | 用途 | 冲突优先级 |
|------|------|------|-----------|
| **AI Authoritative** | `docs/authoritative/` | 架构不变量、接口契约、模块边界 | 最高 |
| **AI Operational** | `TODO.md`, `docs/operational/` | 当前任务、目录导航、执行上下文 | 中 |
| **Human Explanatory** | `DEVLOG.md`, `README.md`, `docs/explanatory/` | 产品说明、设计决策、开发日志 | 最低 |

只有 **AI Authoritative** 文档产生约束力，其他层级仅提供上下文或说明信息。

## 功能

- 代码变更后自动提醒 Agent 更新对应文档
- 按层级强制使用正确的写作模式（声明式 / 叙事式 / 状态式）
- 保持 `TODO.md` 精简（≤80 行），自动归档已完成项
- 保持 `DEVLOG.md` 时效性（≤150 行，近 2 周），自动归档旧条目
- 引导 Agent 以 `docs/DOCS_INDEX.md` 作为唯一入口

## 安装

将 `SKILL.md` 复制到你的 Cursor 项目中：

```bash
mkdir -p .cursor/skills/documentation-system
cp SKILL.md .cursor/skills/documentation-system/
```

然后在项目中建立对应的目录结构：

```
docs/
├── DOCS_INDEX.md                  # AI 入口
├── DOCUMENTATION_SYSTEM.md        # 元文档（宪法）
├── authoritative/ARCHITECTURE.md  # 架构、接口契约、不变量
├── operational/FILE_STRUCTURE.md  # 带注释的目录树
├── explanatory/
│   ├── PRODUCT.md                 # 产品定位、UX 规范
│   ├── DESIGN_NOTES.md            # 设计决策
│   ├── SETUP.md                   # 本地开发
│   └── DEPLOY.md                  # 部署方案
├── plans/                         # 实施计划、方案评审
├── archive/                       # 归档（已完成 TODO、旧 DEVLOG）
└── reference/                     # 外部参考资料
TODO.md                            # 活跃任务
DEVLOG.md                          # 近期开发日志
```

## 代码变更后检查清单

Agent 在每次代码变更后使用此表：

| 变更类型 | 更新文档 |
|----------|---------|
| 架构 / 不变量变更 | `docs/authoritative/ARCHITECTURE.md` |
| 新增 / 修改 API | `docs/authoritative/ARCHITECTURE.md`（接口契约章节） |
| 新增目录 / 关键文件 | `docs/operational/FILE_STRUCTURE.md` |
| 完成 TODO | `TODO.md` → `docs/archive/DONE.md` |
| 设计决策 | `DEVLOG.md` 或 `docs/explanatory/DESIGN_NOTES.md` |
| 开发流程变更 | `docs/explanatory/SETUP.md` |
| 部署流程变更 | `docs/explanatory/DEPLOY.md` |

## 写作模式

| 模式 | 适用范围 | 允许 | 禁止 |
|------|---------|------|------|
| **Authoritative** | `authoritative/` | 声明式、约束、结构化 | 叙事、历史、模糊语言 |
| **Operational** | `TODO.md`, `operational/` | 当前状态、优先级 | 已完成项、设计解释 |
| **Explanatory** | `DEVLOG.md`, `explanatory/`, `README.md` | 叙事、权衡、"为什么" | 约束性语言（"必须"/"禁止"） |

## 许可证

MIT
