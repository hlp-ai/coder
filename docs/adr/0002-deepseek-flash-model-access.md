# v0 模型接入选用 DeepSeek flash

Status: accepted

ADR 0001 锁定最小闭环、技术栈票选用 Python 3.10+ 后，v0 模型接入选 DeepSeek `deepseek-flash`：官方推荐的 OpenAI Python SDK 指向 `https://api.deepseek.com/beta`，Chat Completions 中为六个工具全部启用 `strict: true`，关闭 thinking，密钥显式读取 `DEEPSEEK_API_KEY`。选它而非严格 schema 为 GA 的 OpenAI/Anthropic，是因为工具调用只需支撑「读—改—跑测试」的短闭环，DeepSeek 的低单价（峰值 $0.30/$1.20、谷值 $0.15/$0.60 每 1M token）让反复验证更便宜；代价是 strict 仍为 Beta，工具契约必须全部属性 required、`additionalProperties: false`，不能依赖可选参数默认值。

## Considered Options

- OpenAI GPT-6.2 Sol：严格 schema 为 GA、Responses API 协议最稳，但 $2/$10 的单价在验证阶段收益不抵成本。
- Anthropic Sonnet 5.5：严格 schema 同为 GA，但当前模型 `tool_choice: any/tool` 返回 400，只能改用 `auto`。
- Google Gemini 3.8 Flash：促销价低，但 `tool_choice: validated` 仍是 Preview。

## Consequences

- 工具契约需按 strict 规则收紧：所有对象属性 `required`、`additionalProperties: false`、无 `default` 可选字段；嵌套 `patch` 对象必须完整声明。
- Beta 端点与 strict 行为可能变化；base URL、模型 ID 与工具 schema 应集中在一处，变更时重跑「修复单个失败单测、红转绿」样例。
- 关闭 thinking 以避开 `reasoning_content` 回填与 thinking 模式下的 400；密钥不进仓库。
