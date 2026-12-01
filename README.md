# Skills — 个人 Skill 库

用于构建、存储、更新、审查我创建或使用的各类 WorkBuddy / Agent Skill 的个人仓库。

远程仓库：https://github.com/YuanTian-SJTU/TIna_skills （SSH 推送：`git@github.com:YuanTian-SJTU/TIna_skills.git`，本机需走系统代理 `localhost:15236` 访问 GitHub）

## 目录结构

```
skills/
├── README.md                  # 本文件：索引与使用说明
├── docs/
│   ├── conventions.md         # Skill 编写规范
│   └── review-checklist.md    # 入库/更新前的审查清单
├── skills/
│   └── <skill-name>/          # 每个 skill 一个目录，含 SKILL.md
└── archive/                   # 废弃或合并的 skill（移入而非删除）
```

## Skill 索引

| Skill | 说明 | 触发场景 |
|-------|------|---------|
| [first-principles-task-doer](skills/first-principles-task-doer/SKILL.md) | 从第一性原理拆解任务、重建问题、从零推导方案并执行 | 任务表述粗糙但目标真实；常规做法存疑；需要摆脱路径依赖 |

## 使用方式

**安装到 WorkBuddy（用户级，所有项目生效）：**

```bash
cp -r skills/<skill-name> ~/.workbuddy/skills/
```

**从 WorkBuddy 导出到本仓库（更新流程）：**

```bash
cp -r ~/.workbuddy/skills/<skill-name> skills/
```

## 工作流

1. **构建**：在 `skills/<skill-name>/` 下编写 SKILL.md，遵循 [docs/conventions.md](docs/conventions.md)
2. **审查**：提交前逐项过 [docs/review-checklist.md](docs/review-checklist.md) 并用 `package_skill.py` 校验打包
3. **存储**：通过 git 提交；版本历史即更新日志，重大变更在 commit message 中说明
4. **更新**：直接改 `skills/<skill-name>/SKILL.md`；不再使用的 skill 移入 `archive/` 并注明原因
