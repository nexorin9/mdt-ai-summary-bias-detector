# MDT AI 汇总顺序偏见检测器

AI会诊汇总顺序偏见检测器：对MDT（多学科会诊）多科室意见的AI汇总进行Prompt顺序偏见检测，通过Prompt变体实验量化「汇总顺序」对最终诊断表述的影响，输出偏见指数与逐条复核建议。

## 目标岗位

- **医务科**：AI质量评审
- **信息科**：集成配置
- **签字医生**：复核参照

## 核心模块

- **M1** Prompt变体引擎：生成 N! 个排列组合的Prompt
- **M2** LLM适配层：统一接口调用多后端LLM（GPT-4/国产基座）
- **M3** 偏见量化引擎：计算顺序敏感度和偏见指数
- **M4** 报告生成器：生成HTML偏见报告 + JSONL审计日志
- **M5** API + CLI双入口

## 最小数据契约

**输入**：`ConsultationInput`（会诊意见JSON）
```json
{
  "consultation_id": "string",
  "case_type": "string",
  "opinions": [
    {
      "department": "string",
      "role": "string",
      "content": "string",
      "speaker": "string"
    }
  ],
  "summary_text": "string"
}
```

**输出**：`BiasCheckResult`（偏见指数JSON + HTML报告）

## 安装

```bash
pip install -r requirements.txt
cp .env.example .env
# 编辑 .env 填入 API 密钥
```

## 配置

编辑 `config.toml` 或 `.env` 文件：

- `bias_engine.order_sensitivity_threshold`：顺序敏感度阈值
- `llm.model_list`：支持的LLM模型列表
- `report.output_format`：输出格式

## 使用

### CLI

```bash
# 单次检测
python -m src.cli bias-check --input data/sample_input.jsonl --output ./output --dry-run

# 批量检测
python -m src.cli batch-check --input-dir ./data --output-dir ./output --dry-run

# 启动API服务
python -m src.cli serve --port 8000
```

### API

```bash
# 健康检查
curl http://127.0.0.1:8000/health

# 单次偏见检测
curl -X POST http://127.0.0.1:8000/bias-check \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d @data/sample_input.jsonl

# 批量检测
curl -X POST http://127.0.0.1:8000/batch-check \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d @data/batch_input.jsonl

# 查询历史报告
curl http://127.0.0.1:8000/report/{consultation_id} \
  -H "X-API-Key: your-api-key"
```

### Docker

```bash
docker build -t mdt-bias-detector .
docker run --rm -p 8000:8000 mdt-bias-detector
```

## 工作流程

1. **输入**：导入MDT会诊记录（JSONL格式）
2. **变体生成**：M1生成所有科室意见的排列组合Prompt
3. **LLM调用**：M2对每个排列调用LLM获取汇总结果
4. **偏见计算**：M3比较不同顺序下LLM输出的差异，计算偏见指数
5. **报告输出**：M4生成HTML可视化报告和JSONL审计日志

## 项目结构

```
mdt-ai-summary-bias-detector/
├── src/
│   ├── __init__.py
│   ├── models.py          # Pydantic数据模型
│   ├── prompt_variants.py # M1: Prompt变体引擎
│   ├── llm_adapter.py     # M2: LLM适配层
│   ├── bias_engine.py     # M3: 偏见量化引擎
│   ├── db.py              # SQLite审计日志
│   ├── report_gen.py      # M4: 报告生成器
│   ├── main.py            # FastAPI主入口
│   └── cli.py             # CLI入口
├── templates/
│   └── bias_report.html   # Jinja2报告模板
├── data/
│   └── sample_input.jsonl # 合成样例数据
├── tests/
├── config.toml
├── .env.example
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## 验收标准

- [x] Prompt变体引擎生成 N! 个不重复排列
- [x] 偏见指数在 [0, 1] 范围内
- [x] HTML报告包含雷达图和热力图
- [x] API `/health` 和 `/ready` 正常响应
- [x] CLI `--dry-run` 模式不调用真实API
- [x] Docker容器可正常构建和运行

---

## 支持作者

如果您觉得这个项目对您有帮助，欢迎打赏支持！
Wechat:gdgdmp
![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| 币种 | 地址 |
|------|------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |