# Shipping and Launch

Prepare production launches: pre-launch checklist, feature-flag strategy, staged rollout with decision thresholds, monitoring, error-budget gate, and a rollback plan. Adapted from addyosmani/agent-skills (MIT).

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

Ship behind a flag: deploy with the flag off, enable for the team, then canary at 5% while watching error rate and p95 latency against the rollback thresholds.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/shipping-and-launch.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Shipping and Launch（中文说明）

准备生产发布：上线前清单、功能开关策略、带判定阈值的分阶段放量、监控、错误预算门禁与回滚方案。改编自 addyosmani/agent-skills（MIT）。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

用功能开关发布：先关开关部署，再对团队开启，然后 5% 灰度并按回滚阈值盯错误率与 p95 延迟。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/shipping-and-launch.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=shipping-and-launch).
