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

# 将skill接入项目 nextjs案例

整体思路很简单，分三层：

**第一层：把 skill 文件放进项目**

把 `musk-skill/` 整个文件夹复制到 Next.js 项目根目录下，改名叫 `skills/musk/`。这些 `.md` 文件只在服务端被读取，不会暴露给浏览器。

**第二层：服务端构建 system prompt**

在 `lib/musk-skill.ts` 里写一个加载器，用 Node 的 `fs.readFileSync` 读取 md 文件，按语言（zh/en）和模式（推文/角色扮演/演讲）拼接成完整的 system prompt。核心逻辑是：`SKILL.md` + `style-rules.md` + `worldview.md` 作为基础，角色扮演模式额外追加 `qa-examples.md` 做风格校准。

**第三层：API Route 调用模型**

在 `app/api/musk/route.ts` 里接收前端发来的对话历史、语言和模式参数，调用加载器拿到 system prompt，然后请求 Claude 或 OpenAI 的 API，用流式（streaming）方式把结果返回给前端。前端读 `res.body` 的 ReadableStream，边收边渲染，就有打字机效果。

**数据流长这样：**

```
用户输入
  → 前端 fetch /api/musk（带对话历史）
  → route.ts 调用 musk-skill.ts 拼 system prompt
  → 请求 Claude/OpenAI API（streaming）
  → 流式返回文字块
  → 前端逐字渲染
```

**切换 Claude / OpenAI** 只需要在请求体里传 `provider: 'claude'` 或 `provider: 'openai'`，路由层分发给不同的客户端，其余逻辑完全复用。

**skill 内容更新完全不用改代码**，只需要改 `skills/musk/references/zh/style-rules.md` 这类文件，下次请求时服务端重新读取就生效了。
