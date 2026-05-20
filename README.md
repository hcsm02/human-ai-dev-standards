# 人-AI 协同开发标准 (Human-AI Dev Standards)

> 一套适用于非传统开发者背景、以 AI Agent 为主要开发工具的项目开发标准和配置模板。

## 🎯 适用对象

- 业务专家 / 产品经理 / 非专业开发者
- 使用 AI Agent (Antigravity, Cursor, ChatGPT 等) 进行软件开发
- 希望建立规范化、可复用的人机协作开发流程

## 📁 仓库结构

```
human-ai-dev-standards/
├── README.md                           # 本说明文件
├── docs/                               # 核心文档
│   ├── 人-AI协同项目开发SOP.md           # 全流程 SOP (核心)
│   ├── 项目开发文档体系标准.md            # 文档规范标准
│   └── AI开发错题复盘方法.md              # AI 协作错题沉淀方法
├── templates/                          # 可复用配置模板
│   ├── .agent/workflows/
│   │   └── coding-rules.md             # AI Agent 行为约束规则
│   ├── .husky/
│   │   └── pre-commit                  # Git pre-commit hook
│   └── frontend-config/
│       ├── .eslintrc.json              # ESLint 配置
│       └── package.json.example        # 前端依赖示例
└── prompts/                            # Prompt 模板库
    ├── 需求分析.md
    ├── 设计评审.md
    └── 代码Review.md
```

## 🚀 快速使用

### 新项目初始化

1. **阅读 SOP**：熟悉 `docs/人-AI协同项目开发SOP.md` 中的流程
2. **复制 AI 规则**：将 `templates/.agent/` 复制到新项目根目录
3. **配置 Git Hooks**：按 SOP 中的指引配置 Husky
4. **按流程开发**：遵循 SOP 中的四阶段流程

### 与 AI Agent 协作时

在新项目中提示 AI：
```
请参考 https://github.com/yourname/human-ai-dev-standards 仓库中的 SOP 流程来规划这个项目
```

## 📚 核心内容

### 1. 人-AI 协同项目开发 SOP
- **角色分工**：人负责决策，AI 负责执行
- **四阶段流程**：需求 → 设计 → 实现 → 验证
- **门禁机制**：明确人必须介入的节点
- **变更管理**：计划执行中的调整机制

### 2. 三层防错机制
| 层级 | 工具 | 作用 |
|------|------|------|
| AI 约束 | `.agent/workflows/coding-rules.md` | 防幻觉、防破坏 |
| 代码检查 | ESLint | 静态代码扫描 |
| 提交拦截 | Husky + lint-staged | 阻止问题代码入库 |

### 3. AI 开发错题复盘
- **过程错题池**：完整记录具体案例、错误做法、根因、状态。
- **项目规则**：沉淀与单个项目强相关的稳定规则。
- **全局规则**：沉淀跨项目成立、会影响 AI Agent 行为的原则。
- 详见 `docs/AI开发错题复盘方法.md`。

## 🔄 持续演进

本仓库将随着实践经验不断完善：
- 新增常用 Prompt 模板
- 补充不同技术栈的配置模板
- 记录常见问题和解决方案

## 📝 版本历史

| 版本 | 日期 | 变更内容 |
|------|------|----------|
| v1.1 | 2026-05-20 | 新增 AI 开发错题复盘方法 |
| v1.0 | 2026-01-09 | 初始版本：SOP、文档标准、防错机制 |

---
*维护人: 叶惠娜*
