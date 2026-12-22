# Lean Pilot · 薄肌引擎

数据驱动的增肌减脂动态规划 Web 应用，并支持 **自然语言记录 + 大模型 Function Calling + 本地结构化工具执行**。

## Live Demo

https://lingzehui.github.io/lean-pilot/

GitHub Pages 为静态演示，使用本地规则 Agent；完整大模型工具调用请按下方说明启动 FastAPI 后端。

## 项目亮点

- **滚动规划**：使用 7/14 日窗口观察体重、饮食、训练和恢复趋势，小步修正次日计划。
- **训练量化**：记录动作、重量、次数、组数与 RIR，展示训练容量、估算 1RM 和渐进超负荷建议。
- **Agent 闭环**：大模型解析自然语言并返回工具调用；前端进行白名单与字段校验，再读写 LocalStorage。
- **隐私设计**：健康记录默认仅存浏览器；后端无数据库、无用户历史副本，API Key 只存在于服务端环境变量。
- **可降级演示**：不配置模型时仍可使用本地规则解析明确数字、常见训练动作和计划查询。

## 架构

```text
用户自然语言
    │
    ▼
浏览器 Agent UI ───────► FastAPI /api/agent/chat
    │                         │
    │                         ▼
    │                 OpenAI-compatible LLM
    │                         │ tool_calls
    │                         ▼
    └────────────── 结构化工具调用
                            │
                            ▼
                  白名单 + 参数范围校验
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
       LocalStorage 记录            规划引擎读取
              │                           │
              └──────► 工具结果 ──────────┘
                            │
                            ▼
                   模型生成最终中文反馈
```

后端不直接执行写工具，因为真实健康记录位于浏览器 LocalStorage。工具调用与结果通过对话消息传递，最终写操作由前端白名单函数完成。

## 快速启动

### 仅运行静态版

直接用浏览器打开 `index.html`。静态版包含全部仪表盘、手动记录、趋势分析、备份恢复和本地规则 Agent。

### 启动完整 Agent 版

建议使用 Python 3.11+：

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env            # Windows 可手动复制
```

编辑 `.env`：

```dotenv
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4.1-mini
LLM_API_KEY=your_real_key
```

也可替换为其他兼容 `/chat/completions` 且支持工具调用的模型服务。启动：

```bash
uvicorn app:app --reload
```

访问 `http://127.0.0.1:8000`，Agent 状态应显示“大模型工具调用”。后端 API 文档位于 `/api/docs`。

## 自然语言示例

```text
今天体重74.8kg，睡了7.5小时，摄入2200千卡，蛋白质145克。
```

```text
今天卧推60kg做了4组8次RIR2，高位下拉55kg做了4组10次RIR2。
```

```text
午饭吃了200克鸡胸肉、250克米饭和一份蔬菜，帮我估算并记上。
```

```text
根据我最近的数据，明天应该怎么吃、怎么练？
```

## Agent 工具

| 工具 | 用途 | 是否修改数据 |
|---|---|---|
| `upsert_daily_log` | 写入身体数据、恢复数据或全天已确定总量 | 是 |
| `add_nutrition_entry` | 追加一餐，保留 AI 估算标记 | 是 |
| `add_workout_records` | 新增动作、重量、组次和 RIR | 是 |
| `get_recent_progress` | 查询近期趋势与记录摘要 | 否 |
| `get_tomorrow_plan` | 生成次日饮食与训练计划 | 否 |
| `update_plan_settings` | 切换重组、减脂或瘦增肌阶段 | 是 |

所有写工具在浏览器端再次校验。未知工具、未来日期和越界数值不会写入。

## 测试

```bash
python -m pytest -q
```

后端测试使用模拟模型响应，不访问真实模型、不消耗 API 额度。

## 数据与隐私

- LocalStorage 与域名绑定，更换部署域名前请导出 JSON 备份。
- `.env` 和个人健康备份已加入 `.gitignore`，不得提交到 GitHub。
- 启用大模型后，对话文本会发送给所配置的模型服务；请勿发送不必要的个人敏感信息。
- 本项目是健身记录与规划工具，不替代医生或注册营养师建议。

## 后续路线

- 用户系统与 PostgreSQL 多设备同步
- 智能手环官方 API 自动同步
- 食物营养数据库与可核验的营养估计
- 每晚定时通知与计划确认工作流
- 工具调用成功率、字段纠错率和计划执行率评估
