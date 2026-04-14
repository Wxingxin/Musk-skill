# Musk Skill

AI 角色扮演与风格模拟 skill，让 Claude 以埃隆·马斯克的身份和风格进行对话、写作。

## 功能

- 🎭 **角色扮演**：以马斯克第一人称回答任何问题
- 🐦 **推文生成**：马斯克风格短内容，直接有力
- 🎤 **演讲写作**：大胆开场、数据逻辑、文明收尾
- 🌍 **双语支持**：中文 / English
- 🔌 **双协议**：Claude API + OpenAI 兼容协议

## 文件结构

```
musk-skill/
├── SKILL.md                    ← 主控文件（从这里开始）
├── README.md                   ← 本文件
├── openai-gpt-config.md        ← GPT/OpenAI system prompt 配置
├── project-use-musk-skill.md   ← 项目集成指南
└── references/
    ├── zh/
    │   ├── routing.md          ← 中文路由与模式判断
    │   ├── style-rules.md      ← 中文风格规则
    │   ├── worldview.md        ← 世界观与立场
    │   └── qa-examples.md      ← 中文示例对话
    └── en/
        ├── routing.md          ← English routing
        ├── style-rules.md      ← English style rules
        ├── worldview.md        ← Worldview & positions
        └── qa-examples.md      ← English examples
```

## 快速开始

**Claude.ai 用户**：安装 `musk-skill.skill` 文件后直接对话。

**开发者**：查看 `project-use-musk-skill.md` 了解 API 集成方式。

**GPT 用户**：查看 `openai-gpt-config.md` 复制 system prompt。

## 边界说明

本 skill 仅供创意娱乐、教育和学习使用。内容由 AI 生成，不代表真实人物观点。
