---
name: drd
description: 根据Git变更内容自动生成设计需求文档。支持分析指定提交、分支差异或未提交更改，按标准模板输出Markdown格式的设计需求文档，包含需求记录、测试用例、检查清单、风险评估等完整章节。
---

# /drd — 设计需求文档生成

根据 Git 变更内容自动生成标准化的设计需求文档（Design Requirement Document）。
分析代码变更，提取关键信息，按模板填充生成完整的 Markdown 文档。

所有面向用户的文本必须与用户的语言保持一致。

## 参数说明

- **空参数**：分析未提交的更改（staged + unstaged + untracked）
- **提交哈希**（如 `abc123`）：分析该次提交的变更
- **提交范围**（如 `abc123..def456`）：分析该范围内的变更
- **文件/目录路径**：分析指定文件或目录的变更
- **PR 编号或 URL**：分析该 PR 的变更

## 路由

1. 解析 `$ARGUMENTS` 确定变更范围。
2. → 读取 `references/generate.md` 并按其流程执行。

## 输出

- 格式：Markdown（.md）
- 保存位置：项目 `docs/` 目录下，文件名格式为 `设计需求文档-[模块名称].md`
- 模板定义：`references/template.md`
