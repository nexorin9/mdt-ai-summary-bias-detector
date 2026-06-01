# MDT AI Summary Order Bias Detector

AI consultation summary order bias detector: Detects prompt order bias in AI-generated summaries of MDT (Multi-Disciplinary Team) multi-department opinions. Quantifies the impact of "summary order" on final diagnostic statements through prompt variant experiments, outputting bias index and itemized review recommendations.

## Target Roles

- **Medical Affairs Department**: AI quality review
- **Information Technology Department**: Integration configuration
- **Signing Physicians**: Review reference

## Core Modules

- **M1** Prompt Variant Engine: Generates N! permutations of prompts
- **M2** LLM Adapter Layer: Unified interface for calling multiple backend LLMs (GPT-4 / domestic base models)
- **M3** Bias Quantification Engine: Calculates order sensitivity and bias index
- **M4** Report Generator: Generates HTML bias report + JSONL audit log
- **M5** API + CLI Dual Entry Points

## Minimum Data Contract

**Input**: `ConsultationInput` (consultation opinion JSON)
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

**Output**: `BiasCheckResult` (bias index JSON + HTML report)

## Installation

```bash
pip install -r requirements.txt
cp .env.example .env
# Edit .env to add API keys
```

## Configuration

Edit `config.toml` or `.env` files:

- `bias_engine.order_sensitivity_threshold`: Order sensitivity threshold
- `llm.model_list`: List of supported LLM models
- `report.output_format`: Output format

## Usage

### CLI

```bash
# Single detection
python -m src.cli bias-check --input data/sample_input.jsonl --output ./output --dry-run

# Batch detection
python -m src.cli batch-check --input-dir ./data --output-dir ./output --dry-run

# Start API server
python -m src.cli serve --port 8000
```

### API

```bash
# Health check
curl http://127.0.0.1:8000/health

# Single bias detection
curl -X POST http://127.0.0.1:8000/bias-check \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d @data/sample_input.jsonl

# Batch detection
curl -X POST http://127.0.0.1:8000/batch-check \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d @data/batch_input.jsonl

# Query historical report
curl http://127.0.0.1:8000/report/{consultation_id} \
  -H "X-API-Key: your-api-key"
```

### Docker

```bash
docker build -t mdt-bias-detector .
docker run --rm -p 8000:8000 mdt-bias-detector
```

## Workflow

1. **Input**: Import MDT consultation records (JSONL format)
2. **Variant Generation**: M1 generates all permutations of department opinions
3. **LLM Invocation**: M2 calls LLM for each permutation to get summary results
4. **Bias Calculation**: M3 compares differences in LLM outputs across different orders, calculates bias index
5. **Report Output**: M4 generates HTML visualization report and JSONL audit log

## Project Structure

```
mdt-ai-summary-bias-detector/
├── src/
│   ├── __init__.py
│   ├── models.py          # Pydantic data models
│   ├── prompt_variants.py # M1: Prompt variant engine
│   ├── llm_adapter.py     # M2: LLM adapter layer
│   ├── bias_engine.py     # M3: Bias quantification engine
│   ├── db.py              # SQLite audit log
│   ├── report_gen.py      # M4: Report generator
│   ├── main.py            # FastAPI main entry
│   └── cli.py             # CLI entry
├── templates/
│   └── bias_report.html   # Jinja2 report template
├── data/
│   └── sample_input.jsonl # Synthetic sample data
├── tests/
├── config.toml
├── .env.example
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Acceptance Criteria

- [x] Prompt variant engine generates N! unique permutations
- [x] Bias index is within [0, 1] range
- [x] HTML report contains radar chart and heatmap
- [x] API `/health` and `/ready` respond normally
- [x] CLI `--dry-run` mode does not call real APIs
- [x] Docker container builds and runs normally

---

## Support the Author

If you find this project helpful, feel free to buy me a coffee! ☕

![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| Chain | Address |
|-------|---------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |
