# Basegrad

Basegrad (basegrad.com) turns the work you do most into your own small model, one that can outscore much larger models on that task at a fraction of the cost. Bring the data you already have, from labeled rows and documents to unstructured logs and traces. Basegrad trains an open model on it, scores every version against your own held-out examples, and makes a new version live only when it scores at least as well, so the model keeps improving. Run it through an OpenAI-compatible API on our cloud or your own GPUs, and keep the full weights, with no lock-in.

## Quickstart

Use Python 3.10 or newer with pip. Put a valid fine-tuning file named `train.jsonl` in your working directory, with one JSON object per line.

```bash
python -m pip install -U basegrad openai
basegrad login
```

Sign in or sign up in your browser, check the code, and approve. In the same shell, run the `export GRIDLINE_TOKEN` line printed by login before starting Python. It reads the key from a private file without displaying it.

This example uploads your file and shows the maximum training charge in USD under per-token pricing. The dry run does not start paid training.

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.basegrad.com/openai/v1",
    api_key=os.environ["GRIDLINE_TOKEN"],
)

training = client.files.create(file=open("train.jsonl", "rb"), purpose="fine-tune")
preview = client.fine_tuning.jobs.create(
    model="qwen3.5-9b",
    training_file=training.id,
    extra_body={"dry_run": True},
)
quote = preview.quote
print(quote["per_token"]["max_charge_usd"])
```

For agents, use the MCP server: run it locally with `npx -y @basegrad/mcp`, or connect to the hosted endpoint at `https://api.basegrad.com/mcp`. The server is listed on [Glama](https://glama.ai/mcp/servers/GridlineGPU/gridline-mcp).

## Links

- Website: [basegrad.com](https://basegrad.com)
- Docs: [basegrad.com/docs](https://basegrad.com/docs)
- MCP guide: [basegrad.com/docs/mcp](https://basegrad.com/docs/mcp)
- OpenAPI spec: [basegrad.com/openapi.json](https://basegrad.com/openapi.json)
- For LLMs: [basegrad.com/llms.txt](https://basegrad.com/llms.txt)
- Pricing: [basegrad.com/pricing](https://basegrad.com/pricing)
- Python SDK and CLI: [basegrad on PyPI](https://pypi.org/project/basegrad/)
- MCP server: [@basegrad/mcp on npm](https://www.npmjs.com/package/@basegrad/mcp), `io.github.GridlineGPU/mcp` in the [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GridlineGPU%2Fmcp/versions/latest)

## Public repositories

- [gridline-mcp](https://github.com/basegrad/gridline-mcp): source for the Basegrad MCP server
- [fda-maude-classification-benchmark](https://github.com/basegrad/fda-maude-classification-benchmark): FDA MAUDE benchmark, where a fine-tuned 4B model beat Claude Sonnet 5.5 on all four fields ([results](https://basegrad.com/benchmarks/fda-maude), [case study](https://basegrad.com/blog/fda-device-reports))
- [recipes](https://github.com/basegrad/recipes): runnable recipes for the Basegrad loop
- [wheels](https://github.com/basegrad/wheels): upstream Python wheels our runtime images pin by URL and sha256

## Team

Founded by Akshit Pareek and Kartik Vashishta. Backed by Entrepreneurs First.

## Contact

- Email: [support@basegrad.com](mailto:support@basegrad.com)
- X: [@usegridline](https://x.com/usegridline)
- LinkedIn: [Basegrad](https://www.linkedin.com/company/gridlinegpu/)
