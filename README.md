# My AI Teacher — 中文编程教学与教程编写双技能套件

一套面向 AI 编程助手（支持 Antigravity、Claude Code、Cursor、GitHub Copilot 等兼容 `SKILL.md` 规范的 Agent）的中文**“学 + 练”双技能套件**。

融合了业界广受好评的开源教学与文档方法论（Jane Street `socratic-tutor`、`guided-learning`、GitHub `mentoring-juniors`、Diátaxis 四象限框架与 Codebase-to-Course 导读法），针对中文开发者与跨语言转栈学习场景深度定制。

---

## 包含技能

| 技能目录 | 定位 | 核心能力 |
|---|---|---|
| [`skills/coding-mentor-cn`](./skills/coding-mentor-cn/SKILL.md) | **一对一互动编程导师** | **模式 A（苏格拉底闯关）**：0～5 级技能图谱 + 摸底诊断 + 单题追问 + 间隔复习<br>**模式 B（项目实战带教）**：绝不擅自代写业务代码，4 级渐进排错提示 + 真实证据验收 |
| [`skills/tutorial-author-cn`](./skills/tutorial-author-cn/SKILL.md) | **系统教程与代码库导读作者** | 遵循 **Diátaxis 四象限**（教程 / 操作指南 / 原理解析 / 排错词典）；先调研顶级教材再动笔；支持将任意项目或开源仓库转成中文导读课，自带正反例对比与章节自测题 |

两者内置双向联动：学全新体系时由 `tutorial-author-cn` 产出结构化教材，随后无缝切入 `coding-mentor-cn` 进行苏格拉底出题考核与实战排错。

---

## 目录结构

```text
my_ai_teacher/
├── README.md
├── LICENSE
└── skills/
    ├── coding-mentor-cn/
    │   ├── SKILL.md
    │   └── references/
    │       └── rubric-and-templates.md
    └── tutorial-author-cn/
        ├── SKILL.md
        └── references/
            └── diataxis-and-templates.md
```

---

## 安装方法

### 方式一：使用 `skills` CLI 一键安装（推荐）

```bash
npx skills add tgb4532/my_ai_teacher
```

### 方式二：手动复制到本地 Agent 技能目录

克隆本仓库后，将 `skills/` 下的两个文件夹复制到你所用工具的全局或项目技能目录：

- **Antigravity / 通用 `.agents` 规范**：`~/.agents/skills/`（Windows：`%USERPROFILE%\.agents\skills\`）或项目根目录 `.agents/skills/`
- **Claude Code**：`~/.claude/skills/` 或项目根目录 `.claude/skills/`

---

## 使用示例

安装完成后，在对话中直接用自然语言触发即可：

- **系统学一门技术**：`用 tutorial-author-cn 给我写一份 TypeScript 零基础完整教程`
- **读懂一个开源仓库**：`用 tutorial-author-cn 把当前代码库做成一份中文导读课`
- **苏格拉底出题自测**：`用 coding-mentor-cn 的模式 A，测测我对异步编程的掌握程度`
- **边做项目边学**：`带我开发这个功能，不要替我写代码，卡住时再一步步引导我`

---

## License

[MIT](./LICENSE)
