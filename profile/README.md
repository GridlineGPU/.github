# Gridline

Gridline (gridlinegpu.com) turns the work you do most into your own small model, one that can outscore much larger models on that task at a fraction of the cost. Bring the data you already have, from labeled rows and documents to unstructured logs and traces. Gridline trains an open model on it, scores every version against your own held-out examples, and makes a new version live only when it scores at least as well, so the model keeps improving. Run it through an OpenAI-compatible API on our cloud or your own GPUs, and keep the full weights, with no lock-in.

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

For agents, use the MCP server: run it locally with `npx -y @gridlinegpu/mcp`, or connect to the hosted endpoint at `https://api.gridlinegpu.com/mcp`. It is listed on [Glama](https://glama.ai/mcp/servers/GridlineGPU/gridline-mcp).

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
- [fda-maude-classification-benchmark](https://github.com/GridlineGPU/fda-maude-classification-benchmark): FDA MAUDE benchmark, where a fine-tuned 4B model beat Claude Sonnet 5.5 on all four fields ([results](https://gridlinegpu.com/benchmarks/fda-maude), [case study](https://gridlinegpu.com/blog/fda-device-reports))
- [recipes](https://github.com/GridlineGPU/recipes): runnable recipes for the Gridline loop
- [wheels](https://github.com/GridlineGPU/wheels): upstream Python wheels our runtime images pin by URL and sha256

## Team

Founded by Akshit Pareek and Kartik Vashishta. Backed by Entrepreneurs First.

## Contact

- Email: [support@gridlinegpu.com](mailto:support@gridlinegpu.com)
- X: [@usegridline](https://x.com/usegridline)
- LinkedIn: [Gridline](https://www.linkedin.com/company/gridlinegpu/)
