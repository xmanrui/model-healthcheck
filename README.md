# Model Healthcheck

An [OpenClaw](https://github.com/openclaw/openclaw) skill for testing all configured AI models for availability.

Say "test models", "check models", or "模型健康检查" to trigger it.

## What It Does

1. Reads all configured `provider/model` combinations from your OpenClaw config
2. Tests each model concurrently using `sessions_spawn`
3. Reports results with status, duration, and error details

## Example Output

```
yunyi-claude/claude-opus-4-6 — ✅ OK (2.1s)
openai/gpt-5.3-codex — ✅ OK (1.8s)
volcengine/Doubao-Seed-2.0-Code — ❌ Failed (30s) — timeout

Total: 3 | Passed: 2 | Failed: 1
```

## Trigger Words

- English: "test models", "check models", "model healthcheck"
- 中文: "测试模型", "测试所有模型", "检查模型", "模型健康检查"

## Install

```bash
npx clawhub install model-healthcheck
```

Or manually copy to `~/.openclaw/skills/model-healthcheck/`.

## Notes

- Skips the model currently in use (no need to test itself)
- Supports testing a single model if specified
- Uses list format for platforms that don't support markdown tables (Feishu, WhatsApp, etc.)

## License

MIT

---

# 模型健康检查

一个 [OpenClaw](https://github.com/openclaw/openclaw) 技能，用于测试所有已配置的 AI 模型是否可用。

说"测试模型"、"检查模型"或"模型健康检查"即可触发。

## 功能

1. 从 OpenClaw 配置中读取所有 `provider/model` 组合
2. 并发测试每个模型（使用 `sessions_spawn`）
3. 汇报结果，包含状态、耗时和错误信息

## 输出示例

```
yunyi-claude/claude-opus-4-6 — ✅ OK (2.1s)
openai/gpt-5.3-codex — ✅ OK (1.8s)
volcengine/Doubao-Seed-2.0-Code — ❌ 失败 (30s) — 超时

总计: 3 | 通过: 2 | 失败: 1
```

## 触发词

- 中文: "测试模型"、"测试所有模型"、"检查模型"、"模型健康检查"
- English: "test models", "check models", "model healthcheck"

## 安装

```bash
npx clawhub install model-healthcheck
```

或手动复制到 `~/.openclaw/skills/model-healthcheck/`。

## 说明

- 自动跳过当前正在使用的模型（不需要测试自己）
- 支持指定测试单个模型
- 在不支持 Markdown 表格的平台（飞书、WhatsApp 等）使用列表格式输出

## 许可证

MIT
