# Gridline

Gridline is a managed post-training and batch inference platform for open models.

Fine-tuning, distillation and batch inference are live; reinforcement fine-tuning is next. Every job runs through one OpenAI-compatible API, and you own the weights: download your fine-tuned model and run it on your servers or ours.

## Quickstart

```bash
pip install gridlinegpu
gridline login     # opens your browser; sign in or sign up, then approve
```

Point OpenAI's Python client at Gridline:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.gridlinegpu.com/openai/v1",
    api_key=os.environ["GRIDLINE_TOKEN"],
)

training = client.files.create(file=open("train.jsonl", "rb"), purpose="fine-tune")
job = client.fine_tuning.jobs.create(model="qwen3.5-9b", training_file=training.id)
print(job.gridline["quote"])  # the most it can cost, before it runs
```

For agents, use the MCP server: run it locally with `npx -y @gridlinegpu/mcp`, or connect to the hosted endpoint at `https://api.gridlinegpu.com/mcp`.

## Links

- Website: [gridlinegpu.com](https://gridlinegpu.com)
- Docs: [gridlinegpu.com/docs](https://gridlinegpu.com/docs)
- MCP guide: [gridlinegpu.com/docs/mcp](https://gridlinegpu.com/docs/mcp)
- OpenAPI spec: [gridlinegpu.com/openapi.json](https://gridlinegpu.com/openapi.json)
- For LLMs: [gridlinegpu.com/llms.txt](https://gridlinegpu.com/llms.txt)
- Pricing: [gridlinegpu.com/pricing](https://gridlinegpu.com/pricing)
- Python SDK and CLI: [gridlinegpu on PyPI](https://pypi.org/project/gridlinegpu/)
- MCP server: [@gridlinegpu/mcp on npm](https://www.npmjs.com/package/@gridlinegpu/mcp), `io.github.GridlineGPU/mcp` in the [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GridlineGPU%2Fmcp/versions/latest)

## Public repositories

- [gridline-mcp](https://github.com/GridlineGPU/gridline-mcp): source for the Gridline MCP server
- [wheels](https://github.com/GridlineGPU/wheels): upstream Python wheels our runtime images pin by URL and sha256
- [gtm-stack](https://github.com/GridlineGPU/gtm-stack): a source-available, local-first GTM engineering stack

## Team

Founded by Akshit Pareek and Kartik Vashishta. Gridline is part of the Entrepreneurs First cohort.

## Contact

- Email: [support@gridlinegpu.com](mailto:support@gridlinegpu.com)
- X: [@usegridline](https://x.com/usegridline)
- LinkedIn: [Gridline](https://www.linkedin.com/company/gridlinegpu/)
