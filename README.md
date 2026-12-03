# Kpos 新老版本协调仓库

老版 KPOS（KeyPos）与新版 AIPos **平级共存**期间的唯一协同事实源。两台机器（新版机 / 老版机）都能 clone 本仓库，**所有跨版本约定必须落在这里，不许只留在飞书聊天或某个 agent 的记忆里**。

## 为什么有这个仓库

- 两个版本部署在两台机器上，各自的 kanban 板是**本地 SQLite、互不同步**。
- Hermes 的 memory 是按 profile 隔离的本地存储，不可 diff、不可 review，不能当协作总线。
- 所以跨机器的共享介质只能是 **git**：可审计、可回滚、谁都能读到同一份事实。

## 目录

```
docs/contracts/     接口契约：老版 action ↔ 新版 API 映射、字段对照
docs/migration/     迁移顺序、冻结时间点、兼容窗口
docs/adr/           决策记录（ADR），一条决策一个文件
tasks/              需要两边协同的任务清单（人可读）
```

## 三条铁律

1. **契约先行**：任何跨版本的接口/字段改动，先在本仓库改 `docs/contracts/`，两边合入后再改代码。
2. **一决策一文件**：ADR 编号递增，写明背景、选项、结论、影响面、失效条件。
3. **不写代码**：本仓库只放文档与契约，不放实现。代码改动在各自的代码仓库里做。

## 谁读

| 角色 | 用途 |
|---|---|
| 新版机 agent（pm-aipos / architect / coder） | 改新版前对齐契约，避免"新版实现了老版读不懂的格式" |
| 老版机 agent（老板那台） | 同上，反向 |
| 人 | 开会前看 `docs/adr/` 和 `tasks/coordination.md`，不用翻聊天记录 |

## 同步方式

```bash
# 每次开工前
git pull --rebase

# 改完
git add -A && git commit -m "contract: <改了什么>" && git push
```

实时性要求不到分钟级：一天 pull 一次就够。需要"问一句"的实时沟通走飞书协调群或 agent peer，不写进这里。
