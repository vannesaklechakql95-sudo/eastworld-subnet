# ReasoningAgent 使用指南

> **前置阅读**：若尚未搭建 SN94 基础环境或注册矿工，请先完成 [Miner Guide](guide_for_miner.md) 中的步骤。

---

## 1. 模块概览

`ReasoningAgent` 是一个面向 "Reasoning/推理模型" 的参考矿工实现，主要特性如下：

- **异步反思架构**：将反思（reflection）逻辑放在后台线程执行，前台只负责快速给出动作，避免 20 秒超时。
- **分离的模型职责**：默认使用 `o4-mini` 负责反思、`gpt-4o-mini` 负责即时动作，也可以按需替换为任意兼容 OpenAI 接口的模型。
- **记忆缓冲区**：维护最新的观测、动作及反思结果，帮助模型生成更稳定的计划。
- **可定制提示词**：提示词模板位于 `eastworld/miner/prompts/` 目录，可根据自己的模型或策略调整。

此实现主要用于演示如何把推理模型安全落地，建议在此基础上根据自身需求进行扩展。

---

## 2. 环境与依赖

确保已经完成以下准备：

1. 克隆代码仓库并完成依赖安装（推荐使用 `uv`，也可使用 `pip`）：

   ```bash
   git clone https://github.com/Eastworld-AI/eastworld-subnet
   cd eastworld-subnet

   # 使用 uv（推荐）
   uv venv .venv
   uv sync --inexact
   uv pip install -e .

   # 或使用 pip
   pip install -r requirements.txt
   pip install -e .
   ```

2. 已注册测试网/主网矿工，并可以正常启动 `neurons/miner.py`（参见 [Miner Guide](guide_for_miner.md)）。

---

## 3. 配置 LLM 凭证

`ReasoningAgent` 通过 **OpenAI 兼容协议** 与大模型服务交互，因此既可以直接连接 OpenAI，也可以接入提供兼容接口的 Gemini API、本地 vLLM/SGLang 以及其他代理服务。

### 3.1 使用 OpenAI 官方接口

```dotenv
OPENAI_API_KEY=sk-...
# OPENAI_BASE_URL=https://api.openai.com/v1          # 可选，默认为该地址
# OPENAI_ORG_ID=...                                  # 部分企业账号需要
# OPENAI_PROJECT=...                                 # 如使用新的组织结构，可选
```

### 3.2 使用 Gemini API（OpenAI 兼容端点）

```dotenv
GEMINI_API_KEY=...
# GEMINI_API_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/  # 可选，如需切换区域或代理
```

> `ReasoningAgent` 会在未检测到 `OPENAI_API_KEY` 时自动回退到 `GEMINI_API_KEY` / `GOOGLE_API_KEY`，并默认使用 Google 官方提供的 OpenAI 兼容 Base URL。若你使用自建代理，也可以显式设置 `OPENAI_BASE_URL` 指向对应服务。

`neurons/miner.py` 会自动加载 `.env` 文件，或你也可以在启动前手动 `export`。

如使用 vLLM/SGLang 等本地兼容服务，请将 Base URL 指向对应的反向代理地址，并确认模型名称与实例实际可用模型一致。

---

## 4. 切换到 ReasoningAgent

默认入口文件 `neurons/miner.py` 仍然启用了 `JuniorAgent`。要启用推理矿工，请修改该文件的导入与上下文：

1. 取消 `ReasoningAgent` 的导入注释，并按需移除 `JuniorAgent`：

   ```python
   from eastworld.miner.reasoning import ReasoningAgent
   ```

2. 在文件末尾用 `ReasoningAgent` 替换原有的 `JuniorAgent`：

   ```python
   if __name__ == "__main__":
       load_dotenv()

       with ReasoningAgent(
           reflection_model="o4-mini",      # 负责反思/规划的模型
           action_model="gpt-4o-mini",      # 负责即时动作决策的模型
           reflection_step=5,                # 累积多少个 Observation 后触发一次反思
       ) as miner:
           while True:
               bt.logging.info(f"Miner is running... {time.time()}")
               time.sleep(30)
   ```

   > 如果使用 Gemini，请将 `reflection_model` / `action_model` 分别替换为你的 Gemini 模型名称，例如 `gemini-2.0-flash-thinking-exp` 与 `gemini-2.0-flash`。

3. 如果所用模型不支持 `tool_choice="required"`，请在 `eastworld/miner/reasoning.py` 中将该参数改为 `"auto"`。

---

## 5. 启动矿工

完成上述修改后，即可像运行其他矿工一样启动进程：

```bash
# 激活虚拟环境（如使用）
source .venv/bin/activate

# 启动测试网示例
python neurons/miner.py \
  --subtensor.network test \
  --netuid 288 \
  --wallet.name YOUR_WALLET \
  --wallet.hotkey YOUR_HOTKEY \
  --logging.debug \
  --axon.port LOCAL_PORT \
  --axon.external_port EXTERNAL_PORT \
  --axon.external_ip EXTERNAL_IP
```

> 确保外网 IP:PORT 可被验证节点访问（可在其他主机上执行 `curl http://EXTERNAL_IP:EXTERNAL_PORT/info` 做连通性检查）。

若要部署到主网，只需将 `--netuid` 切换为 `94`，其它流程与测试网一致。

---

## 6. 关键机制与可调选项

- **Reflection Step (`reflection_step`)**：累积多少条最新观测后触发一次后台反思。数值越大，反思越慢但更稳定；越小则计划更新更频繁。
- **默认目标 (`self.goals`)**：在 `ReasoningAgent.__init__` 中定义，可根据个人策略调整。
- **动作/反思提示词**：位于 `eastworld/miner/prompts/` 下的 `reasoning_system.txt`、`reasoning_reflection.txt`、`reasoning_action.txt`，可结合自有模型的行为特点修改。
- **记忆长度**：`memory_reflection` / `memory_action` / `observations` 的 `maxlen` 控制历史保留长度，可根据算力和模型上下文能力调整。
- **多模型支持**：如需拆分为本地模型 + 远程模型，可在初始化时分别传入不同的 `reflection_model` 与 `action_model`，并结合 `OPENAI_BASE_URL` / `GEMINI_API_BASE_URL` 指向对应服务。

---

## 7. 调试与排错提示

- **持续 `standby`**：若长时间只看见 `standby` 行为，说明反思线程尚未完成计划，检查日志或降低 `reflection_step`。
- **429/限流**：推理模型通常单价较高且易触发限流，建议预留退避重试机制，或在本地部署兼容接口。
- **JSON 解析失败**：反思或动作提示词返回的 JSON 结构异常时会被 `json_repair` 纠正，但仍建议优化提示词或缩短输出，减少模型幻觉。
- **长延迟**：如反思阶段持续超过 60 秒会触发超时，可根据模型性能调整 `max_output_tokens`、`reasoning.effort` 或改用更快模型。

---

通过以上步骤，即可在现有框架中完成 `ReasoningAgent` 的启用与基础定制。欢迎在此实现上继续扩展自己的记忆体系、工具调用或多阶段决策逻辑，以适配更复杂的 Eastworld 任务与评测标准。
