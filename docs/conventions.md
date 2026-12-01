# Skill 编写规范

## 硬性要求

1. **frontmatter 三要素**：`name`（kebab-case）、`description`、`agent_created: true`，缺一不可
2. **description 写触发条件**：第三人称，包含"何时使用"和"何时不使用"，让路由能精准命中、不误触发
3. **正文指令式写法**：用祈使句（"拆解到基本事实"），不用第二人称（"你应该…"）
4. **单一 SKILL.md 控制在 5k 词内**：详细参考材料拆到 `references/`，可执行代码放 `scripts/`，产出模板放 `assets/`

## 结构约定

```
<skill-name>/
├── SKILL.md        # 必需：frontmatter + 指令正文
├── scripts/        # 可选：可执行脚本（PDF 处理、格式转换等确定性操作）
├── references/     # 可选：按需加载的参考资料（schema、政策、长文档）
└── assets/         # 可选：产出物模板（PPT 模板、代码脚手架、字体）
```

## 设计原则

- **进度披露**：SKILL.md 只放核心流程；细节按需加载，不一次性灌入上下文
- **面向另一个 AI 实例写作**：写的是"让另一个 WorkBuddy 有效执行"的程序性知识，不是给人看的说明文档
- **先跑真实任务再沉淀**：skill 应来自真实使用中的重复劳动，而非凭空设计；使用后发现的卡点要回流更新

## 命名

- 用动词开头描述功能：`first-principles-task-doer`、`pdf-text-extractor`
- 避免与内置 skill、已装插件重名；新增前在 `~/.workbuddy/skills/` 下检查一遍
