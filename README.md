# Skills

自定义 Skill 集合，用于扩展 AI 编程助手的能力。

## 包含的 Skill

| Skill | 命令 | 说明 |
|-------|------|------|
| **cr** | `/cr` | 自动化代码评审。支持本地分支、PR、指定提交、文件级别的评审，可自动修复问题。 |
| **drd** | `/drd` | 设计需求文档生成。根据 Git 变更内容自动分析，按标准模板输出 Markdown 格式的设计需求文档。 |
| **git-committer** | `/git-committer` | 智能提交。分析 Git 变更内容并生成符合规范的 commit 信息。 |

## 目录结构

```
skills/
├── cr/                        # 代码评审
│   ├── SKILL.md               # 入口：路由与模式选择
│   └── references/            # 评审流程参考文档
│       ├── local-review.md    # 本地评审流程
│       ├── pr-review.md       # PR 评审流程
│       ├── teams-review.md    # 多 Agent 对抗评审
│       ├── code-checklist.md  # 代码检查清单
│       ├── doc-checklist.md   # 文档检查清单
│       ├── judgment-matrix.md # 风险等级与修复策略
│       └── ...
├── drd/                       # 设计需求文档生成
│   ├── SKILL.md               # 入口：参数说明与路由
│   └── references/
│       ├── template.md        # 文档模板（10章节）
│       └── generate.md        # 生成流程（5步）
├── git-committer/             # 智能提交
│   └── SKILL.md
└── .gitignore
```

## 使用方式

在 AI 编程助手中直接输入对应命令即可调用：

```bash
# 代码评审
/cr                    # 评审未提交的更改
/cr abc123             # 评审指定提交
/cr abc123..def456     # 评审提交范围
/cr src/foo.java       # 评审指定文件

# 生成设计需求文档
/drd                   # 基于未提交更改生成
/drd abc123            # 基于指定提交生成

# 生成 commit 信息
/git-committer         # 分析当前变更并生成提交信息
```

## 适配项目规则

Skill 支持加载项目级规则文件（`.trae/rules/project_rules.md`），可在项目根目录下创建该文件来自定义评审规则。
