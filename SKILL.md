---
name: documentation-system
description: Maintain project documentation following the three-tier system (Authoritative, Operational, Explanatory). Use when creating, updating, or organizing documentation, after making code changes that may require documentation updates, when the user mentions docs, README, TODO, DEVLOG, architecture, or file structure.
---

# Documentation System

项目采用三层文档体系，以 `docs/DOCUMENTATION_SYSTEM.md` 为宪法。

## 文档分类

| 类别 | 目录 | 写作模式 | 冲突优先级 |
|------|------|---------|-----------|
| **AI Authoritative** | `docs/authoritative/` | 声明式、约束、结构化。禁止叙事和模糊语言 | 最高 |
| **AI Operational** | `TODO.md`, `docs/operational/` | 当前状态、优先级。禁止已完成项和设计解释 | 中 |
| **Human Explanatory** | `DEVLOG.md`, `README.md`, `docs/explanatory/` | 叙事、权衡、"为什么"。禁止约束性语言 | 最低 |

**唯一约束源**是 AI Authoritative，其他类别不产生约束。

## 入口文件

`docs/DOCS_INDEX.md` 是 AI 工具的唯一入口。首次接触项目时先读此文件。

## 代码变更后检查清单

每次代码变更后，对照此表决定是否需要更新文档：

| 变更类型 | 更新文档 |
|----------|---------|
| 架构/不变量变更 | `docs/authoritative/ARCHITECTURE.md` |
| 新增/修改 API | `docs/authoritative/ARCHITECTURE.md`（接口契约章节） |
| 新增目录/关键文件 | `docs/operational/FILE_STRUCTURE.md` |
| 完成 TODO | `TODO.md` → `docs/archive/DONE.md` |
| 设计决策 | `DEVLOG.md` 或 `docs/explanatory/DESIGN_NOTES.md` |
| 开发流程变更 | `docs/explanatory/SETUP.md` |
| 部署流程变更 | `docs/explanatory/DEPLOY.md` |

## 维护规则

- **TODO.md**: 仅活跃任务，≤80 行。已完成项移至 `docs/archive/DONE.md`
- **DEVLOG.md**: 保留近 2 周，≤150 行。旧条目归档至 `docs/archive/devlog-YYYY-MM.md`

## 写作模式速查

写文档前确认目标文件属于哪一层，严格遵守对应模式：

- **Authoritative 模式**: 用"必须"/"禁止"等约束语言，声明式，无叙事
- **Operational 模式**: 只反映当前状态，禁止历史信息
- **Explanatory 模式**: 自然语言叙事，解释"为什么"，禁止"必须"/"禁止"

## 工作流

1. 代码变更完成后，对照上方检查清单确定需要更新的文档
2. 确认目标文件的文档类别，切换到对应写作模式
3. 更新文档内容
4. 检查 TODO.md 和 DEVLOG.md 是否超出行数限制，需要时执行归档

## 目录结构参考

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
├── archive/                       # 归档（DONE.md、旧 DEVLOG）
└── reference/                     # 外部参考资料
TODO.md                            # [Operational] 活跃任务
DEVLOG.md                          # [Explanatory] 近期开发日志
README.md                          # [Explanatory] 项目门面
```
