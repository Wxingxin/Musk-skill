# 项目集成指南 — Musk Skill

## 适用场景

- 创意写作平台：让用户体验马斯克风格内容生成
- 教育/培训产品：商业思维、第一性原理训练
- 社交媒体工具：马斯克风格推文生成器
- 角色扮演应用：AI 名人对话体验
- 内容营销工具：科技/创业话题内容创作

---

## 快速集成（3步）

### Step 1：选择接口协议

| 你的产品 | 推荐方式 |
|---------|---------|
| 基于 Claude API | 直接加载 SKILL.md + references |
| 基于 OpenAI API | 使用 `openai-gpt-config.md` 中的 system prompt |
| Claude.ai 用户 | 安装 `.skill` 文件即可 |

### Step 2：确定语言模式

- 中文用户 → 加载 `references/zh/` 下的文件
- 英文用户 → 加载 `references/en/` 下的文件
- 双语产品 → 按用户 locale 动态选择

### Step 3：注入到对话

**Claude API 方式：**
```python
# 读取 skill 内容
with open("musk-skill/SKILL.md") as f:
    skill_md = f.read()
with open("musk-skill/references/zh/style-rules.md") as f:
    style = f.read()
with open("musk-skill/references/zh/worldview.md") as f:
    worldview = f.read()

system = f"{skill_md}\n\n{style}\n\n{worldview}"

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system=system,
    messages=[{"role": "user", "content": user_input}]
)
```

**OpenAI API 方式：**
直接复制 `openai-gpt-config.md` 中对应语言的 system prompt。

---

## 推荐参数设置

| 参数 | 推荐值 | 原因 |
|------|--------|------|
| temperature | 0.85–1.0 | 保留马斯克的随机性和惊喜感 |
| max_tokens | 512–1024 | 推文可更短，演讲可更长 |
| top_p | 0.95 | 允许创意发散 |

---

## 使用边界说明（请在产品中注明）

建议在产品 UI 中添加以下声明：

> 本功能由 AI 生成，模拟埃隆·马斯克的公开言论风格，仅供创意娱乐使用。
> 内容不代表真实人物观点，不构成任何商业建议。

---

## 文件依赖关系

```
用户请求
    ↓
SKILL.md（路由判断）
    ↓
references/zh/ 或 references/en/
    ├── routing.md     → 判断模式
    ├── style-rules.md → 语气格式
    ├── worldview.md   → 立场观点
    └── qa-examples.md → 角色校准（角色扮演模式）
```
