# Skill 审查清单

入库或更新任何 skill 前逐项确认。

## 元数据

- [ ] `name` 为 kebab-case，与目录名一致
- [ ] `description` 为第三人称，同时写明"何时使用"与"何时不使用"
- [ ] `agent_created: true` 已写入 frontmatter

## 内容质量

- [ ] 正文为指令式写法，无"你应该/你可以"等第二人称
- [ ] 核心流程能在 SKILL.md 内讲清，未超 5k 词；超出部分已拆到 references/
- [ ] 不含与内置 skill 重复的能力；如有重叠，写明差异点
- [ ] 无虚构的工具、API、参数；引用的脚本/文件真实存在于包内
- [ ] 至少一个具体示例演示完整流程

## 验证

- [ ] 已用 init_skill.py 模板或手工确保目录结构合法（SKILL.md 在 skill 根目录）
- [ ] 已运行 package_skill.py 通过校验并成功打包
- [ ] 已实跑一次触发 + 完整输出（如本仓库 first-principles-task-doer 的验证记录）

## 提交规范

- [ ] README.md 索引表已添加/更新该 skill 条目
- [ ] commit message 说明变更类型：新建 / 迭代 / 废弃（移入 archive/）
