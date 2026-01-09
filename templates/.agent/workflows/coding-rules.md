---
description: AI 编码规范与防错指南
---

# AI 编码规范与防错指南

本指南旨在防止 AI 在开发过程中的常见错误（幻觉、误改、过时写法），并建立代码保护机制。

## 1. 🛑 禁止行为 (Forbidden Behaviors)

1.  **禁止幻觉 API**:
    *   严禁猜测库或框架的 API（例如：不要臆造不存在的 Tailwind 类或 Python 库方法）。
    *   **必须**: 先阅读相关文档或搜索现有代码库中的用法 (`grep_search`)。

2.  **禁止破坏性修改**:
    *   严禁修改标有 `// @ai-protected` 或 `# @ai-protected` 的代码块。
    *   **例外**: 只有在用户明确指令要求修改该特定功能时，方可请求用户解除保护。

3.  **禁止使用过时语法**:
    *   **React**: 禁止使用 Class Component，必须使用 Functional Component + Hooks。
    *   **Python**: 尽量使用 Type Hints (typing)，避免老旧的写法。

4.  **禁止仅外观的无意义重构**:
    *   除非为了修复 Bug 或提升性能，否则不要随意改变代码风格或结构。

## 2. 🛡️ 代码保护机制 (Code Protection)

为了防止关键功能被误改，AI 需遵循以下规则：

*   **添加保护**:
    *   当完成一个核心算法、关键组件或复杂逻辑且验证通过后，**必须**在文件头或函数上方添加标记：
        ```typescript
        // @ai-protected: 核心支付逻辑，逻辑复杂请勿随意修改
        ```
*   **遵守保护**:
    *   在编辑文件前，先检查是否存在 `@ai-protected` 标记。
    *   如果存在，停止自动编辑，向用户确认修改意图。

## 3. 🛠️ 技术栈约束 (Tech Stack Constraints)

### Frontend (Next.js)
*   **Styling**: 必须使用 **Tailwind CSS**。
    *   ❌ 禁止: `style={{ ... }}` (内联样式), CSS Modules (除非特例)。
    *   ✅ 推荐: `clsx` 或 `tailwind-merge` 处理动态类名。
*   **State**: 优先使用 Context 或 Zustand，避免过深的 Prop Drilling。
*   **Components**: 组件应细粒度拆分，保持单一职责。

### Backend (FastAPI)
*   **Async**: 数据库 I/O 操作必须使用 `async/await`。
*   **Pydantic**: 严格使用 Pydantic Model 进行数据验证。
*   **Error Handling**: 使用 `HTTPException` 而不是直接抛出原生异常。

## 4. 📝 样式与规范 (Style & Standards)

*   **命名**:
    *   Python: `snake_case` (变量/函数), `PascalCase` (类)。
    *   TS/JS: `camelCase` (变量/函数), `PascalCase` (组件/类), `UPPER_CASE` (常量)。
*   **注释**:
    *   代码逻辑复杂处必须加注释（中文）。
    *   API 接口必须编写详细的文档字符串 (DocStrings)。

## 5. ✅ 编码前自检流程 (Pre-coding Checklist)

在开始编写代码前，AI 必须执行以下心理检查：

1.  [ ] **理解上下文**: 我是否已经阅读了相关联的文件？
2.  [ ] **检查依赖**: 我要用的库是否已经安装？版本是否兼容？
3.  [ ] **搜索验证**: 我要调用的 API 是真实存在的吗？（使用工具验证）
4.  [ ] **保护检查**: 该文件是否被 `@ai-protected` 保护？

---
*此文件作为 Antigravity Agent 的行为准则，在规划和执行任务时优先参考。*
