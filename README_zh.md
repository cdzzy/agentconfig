# agentconfig 🔧

**用自然语言配置 AI 智能体 —— 业务用户与 AI 智能体之间缺失的那一层。**

不再需要手写复杂的 prompt 工程。用普通语言描述你想要的智能体行为，agentconfig 自动生成结构化配置、约束规则和护栏策略。

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-368%20passing-brightgreen)](tests/)

[English](./README.md) | **中文**

---

## 问题背景

配置 AI 智能体很痛苦。你需要：

- 手工调试提示词直到得到稳定输出
- 用硬编码字符串拼接约束条件
- 在代码各处分散维护护栏逻辑
- 每次业务需求变化都要重写配置

**agentconfig 让配置智能体像写需求文档一样简单。** 三层架构——语义层、运行时层、UI层——将业务意图自动转化为可执行的智能体配置。

---

## 功能特性

- 🗣️ **自然语言配置** — 用中文/英文描述智能体行为，自动生成结构化配置
- 🛡️ **约束与护栏** — 内置关键词过滤、主题限制、输出格式验证
- 🔄 **LiteLLM 兼容** — 支持 `provider/model` 格式，一行切换100+种 LLM
- 🎛️ **Web UI** — 内置 Flask 管理界面，可视化编辑配置
- 📦 **版本控制** — 追踪配置变更，支持 diff 对比
- 🔌 **框架适配器** — 支持 LangChain、CrewAI、AutoGen 直接集成

---

## 安装

```bash
pip install agentconfig
```

---

## 快速上手

```python
from agentconfig import ConfigGenerator, AgentConfig

# 用自然语言描述你的智能体
gen = ConfigGenerator(llm="openai/gpt-4o")  # 支持 LiteLLM 格式

config = gen.generate("""
    创建一个客服智能体：
    - 只回答产品相关问题
    - 不得透露竞争对手信息
    - 回答保持友好专业
    - 遇到投诉自动升级到人工
""")

# 直接使用生成的配置
print(config.system_prompt)       # 自动生成的系统提示词
print(config.constraints)         # 提取的约束规则列表
print(config.guardrails)          # 护栏策略

# 应用到智能体
agent = MyAgent(config=config)
response = agent.run("你们的退款政策是什么？")
```

---

## 三层架构

### 语义层（Semantic Layer）

将自然语言意图转化为结构化配置：

```python
from agentconfig.semantic import IntentParser

parser = IntentParser()
intent = parser.parse("帮助用户排查技术问题，禁止分享账户密码")

print(intent.role)          # "技术支持"
print(intent.restrictions)  # ["不分享密码", "不访问用户账户"]
print(intent.tone)          # "专业耐心"
```

### 运行时层（Runtime Layer）

在实际执行时验证和过滤智能体行为：

```python
from agentconfig.runtime import RuntimeGuard

guard = RuntimeGuard(config)

# 输出检查
result = await guard.check_output(agent_response)
if result.violated:
    print(f"护栏触发: {result.rule} — {result.reason}")

# 工具调用过滤
allowed = guard.filter_tools(available_tools)
```

### LLM 语义约束

将简单关键词过滤升级为语义级别验证：

```python
from agentconfig import SemanticConstraint

constraint = SemanticConstraint(
    rule="不得向用户推荐竞争对手产品",
    judge_model="gpt-4o-mini",
    threshold=0.85
)

result = constraint.check("你可以试试 XX 竞品，他们功能更全面")
# → ConstraintResult(violated=True, reason="提及了竞争对手品牌")
```

---

## LiteLLM 格式支持

```python
# 支持任意 provider/model 格式
config = AgentConfig(model="openai/gpt-4o")
config = AgentConfig(model="anthropic/claude-3-5-sonnet")
config = AgentConfig(model="ollama/qwen2.5:7b")    # 本地模型
config = AgentConfig(model="azure/gpt-4o-deploy")   # Azure
config = AgentConfig(model="gpt-4o")               # 向后兼容（无前缀）
```

---

## 框架集成

### LangChain

```python
from agentconfig.adapters.langchain import to_langchain_config
from langchain.agents import AgentExecutor

lc_config = to_langchain_config(config)
executor = AgentExecutor.from_agent_and_tools(
    agent=agent,
    tools=tools,
    **lc_config
)
```

### CrewAI

```python
from agentconfig.adapters.crewai import to_crew_agent

crew_agent = to_crew_agent(config, tools=[web_search, calculator])
```

---

## 配置版本控制

```python
config_v1 = gen.generate("客服机器人，语气友好")
config_v2 = gen.generate("客服机器人，语气友好，自动分类工单")

diff = config_v1.diff(config_v2)
print(diff.added_constraints)    # 新增约束
print(diff.changed_prompts)      # 变更的提示词部分
```

---

## Web UI

```bash
python -m agentconfig.ui
# 访问 http://localhost:5000 进行可视化配置管理
```

---

## 典型使用场景

| 场景 | 配置关键词 | 应用效果 |
|------|-----------|---------|
| 客服机器人 | 合规约束、升级策略 | 自动过滤违规输出 |
| 销售智能体 | 竞品屏蔽、话术规范 | 保持品牌一致性 |
| 代码审查 | 安全策略、格式规范 | 符合企业安全标准 |
| 内容审核 | 违规词库、语义护栏 | 多层内容过滤 |

---

## 对比同类方案

| 功能 | agentconfig | 手写 Prompt | LangChain | Guardrails AI |
|------|------------|------------|-----------|---------------|
| 自然语言配置 | ✅ | ❌ | ❌ | ❌ |
| 语义级约束 | ✅ | ❌ | ❌ | ✅ |
| 多框架适配 | ✅ | ❌ | N/A | ⚠️ |
| 可视化 UI | ✅ | ❌ | ❌ | ❌ |
| 版本 diff | ✅ | ❌ | ❌ | ❌ |
| 零依赖核心 | ✅ | ✅ | ❌ | ❌ |

---

## 路线图

- [x] CLI 工具（serve/create/validate/list-templates/export）
- [x] 研究型智能体模板（research-agent，参考 AI-Scientist 模式）
- [x] LangChain/LangGraph/OpenAI 格式导出
- [x] MCP 工具定义格式导出
- [x] `.\agent/` 便携目录规范（[docs/AGENT_SPEC.md](docs/AGENT_SPEC.md)）
- [x] SKILL.md 导入兼容（SkillImporter）
- [x] A2A（Agent2Agent）Card 导出
- [x] **团队/组织配置共享**（`LayeredConfigResolver`：组织 → 团队 → 智能体三层继承，且只收紧不放宽的合并规则）✅ (v2.6.0)
- [x] **DSPy 导出**（`export_dspy_program` / `save_dspy_program` —— Signature + Module 骨架，含 LM 映射、约束镜像与优化器模板）✅ (v2.7.0)
- [ ] 配置模板市场（社区共享）
- [ ] 自动重要性评分（LLM Judge）

---

## 团队 / 组织配置共享

真实部署不会为每个智能体从零写配置：策略先由组织决定，团队再细化，最后才到
具体智能体。与其复制粘贴配置，不如把这几层组合起来。

```python
from agentconfig.org import LayeredConfigResolver

resolver = (
    LayeredConfigResolver()
    .add_file("configs/organization.yaml", "organization")
    .add_file("configs/team.yaml", "team")
    .add_file("configs/agent.yaml", "agent")
)

config = resolver.resolve_config()   # 经 schema 校验的 AgentConfig
print(resolver.explain())            # 哪个层设置了哪个字段
```

也可以一次加载整个目录 —— 缺失的层会被跳过，所以只定义用得到的层即可：

```python
resolver = LayeredConfigResolver.from_directory("configs/")
```

**合并规则是单调的：下级只能收紧上级策略，永远不能放松。**

| 字段 | 规则 | 原因 |
|------|------|------|
| `constraints` | 按 `id` **合并**（同 id 时下级覆盖） | 智能体不能靠"不写"来丢掉组织级护栏 |
| `tools_disabled` | 取**并集** | 下级无法重新启用上级禁用的工具 |
| `tools_enabled` | 与上级白名单**求交集** | 下级只能收窄工具面，不能扩大 |
| 其余字段 | 深度合并，下级优先 | 常规覆盖语义 |

`explain()` 回答"这个值是哪来的"，排查"为什么被拦了"时很有用：

```python
{
  "name":      {"source": "agent",        "layers": ["organization", "agent"], "value": "billing-agent"},
  "model":     {"source": "team",         "layers": ["organization", "team"],  "value": {...}},
  "max_turns": {"source": "organization", "layers": ["organization"],          "value": 10},
}
```

如果需要在自有工具里复用同样的语义，可直接使用导出的 `deep_merge`、
`merge_constraints` 与 `merge_config_data`。

---

## 导出到 DSPy

AgentConfig 把业务意图编译成配置；DSPy 把提示词编译成程序。`export_dspy_program`
把两者桥接起来：把一个 `AgentConfig` 转成可运行的 DSPy 骨架，让守护运行时的
约束也同时塑造 DSPy 优化器要调优的提示词。

```python
from agentconfig import AgentConfig, save_dspy_program

config = AgentConfig.load("support_bot.json")
save_dspy_program(config, "support_bot_dspy.py")
```

生成的文件是自包含的（导出时不会导入 DSPy）：

- `SupportBotSignature(dspy.Signature)` — docstring 携带系统提示词和每条约束描述；字段为 `user_input` → `answer`。
- `SupportBotProgram(dspy.Module)` — 默认使用 `ChainOfThought`；传 `reasoning=False` 则改用普通 `Predict`。
- `LM_ARGS` — provider 映射为 LiteLLM 风格的模型字符串（`openai/...`、`anthropic/...`、`ollama_chat/...`），外加 temperature、max tokens，以及设置过的 `api_base`。
- `check_constraints(text)` — `ConstraintEngine` 的无依赖镜像，覆盖关键词、长度、语气、升级与自定义正则规则；`semantic_judge` 约束需要手工接线。
- `build_program()` — 配置 `dspy.LM(**LM_ARGS)` 并返回模块。
- 优化器模板 — 使用 `BootstrapFewShotWithRandomSearch`、`GEPA` 或 `SIMBA`（传 `include_optimizer=False` 可省略）。

然后装上 DSPy 即可运行：

```bash
pip install dspy
python support_bot_dspy.py
```

`module_name` 可覆盖生成的类基名。

---

## `.\agent/` 便携目录规范

agentconfig 实现了 `.\agent/` 目录标准——一个可被 Claude Code、Cursor、Windsurf 等工具共享的 Agent 配置规范。

详细规范请参阅：[`docs/AGENT_SPEC.md`](docs/AGENT_SPEC.md)

```python
from agentconfig.portable import load_agent_dir, save_agent_dir, AgentDir

# 加载 .agent/ 目录
config = load_agent_dir('.agent/')

# 导出到 .agent/ 目录
save_agent_dir(config, '.agent/')

# 导入 SKILL.md
from agentconfig.importers.skill_seeker import import_skill
config_dict = import_skill('skills/research/SKILL.md')
```

---

## 示例

```
examples/
  01_quickstart.py            # 5分钟上手
  02_customer_service.py      # 客服机器人完整配置
  03_langchain_integration.py # LangChain 集成
  04_semantic_constraints.py  # 语义级约束演示
  05_config_versioning.py     # 版本控制与 diff
```

---

## 许可证

MIT © cdzzy
