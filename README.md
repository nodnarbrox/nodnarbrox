# Brandon Davis | AI Engineer

## I ran a 177B model from UEFI on a 12 GB RTX 3060

How do you generate text with a model whose weights are about 90 GB on a GPU with 12 GB of memory? I directed and validated a Rust runtime that used GPU and CPU expert caches with weights backed by storage. It produced two archived outputs at **1.91 warm decode tokens/s** on an RTX 3060 passed through to a KVM guest. [Read the 177B benchmark and see the outputs](https://github.com/nodnarbrox/uefi-gpu/blob/main/docs/FRONTIER-177B.md)

[![Historical Qwen2.5-1.5B Q8 decode checkpoints rose from 2.08 to 164 tokens per second on the passed-through RTX 3060.](assets/uefi-q8-decode.png)](https://github.com/nodnarbrox/uefi-gpu/blob/main/docs/BENCHMARKS.md)

The chart is a separate experiment with **Qwen2.5-1.5B Q8**. Its final short-context decode result effectively tied a pinned llama.cpp run on the same card. [Source and benchmark conditions](https://github.com/nodnarbrox/uefi-gpu)

## Three problems I wanted to get to the bottom of

- **A video stream said “ready” at 16 seconds. The verified frame took 54.** In the lab a scheduling change cut time to the first frame by 23%. On a live source it produced both the fastest and slowest runs. [Beam timings and what I held back](projects.md#beam-streaming-performance)
- **A chatbot and its product card had to agree on the price.** I tied both to verified storefront data on the server and kept the cart and session context in the workflow. [Shopify and Messenger sales agent](https://github.com/nodnarbrox/ai-sales-agent)
- **A garage assistant had to know when to ask for the model number.** I built a public demo that checks citations against exact-model evidence. It runs in Python with 12 fictional cases. [Try the grounding demo](https://github.com/nodnarbrox/garage-llm-grounding)

## More projects

| Project | What you can inspect |
| --- | --- |
| [FrontierSwarm](https://github.com/nodnarbrox/frontierswarm-case-study) | The setup where adding a second device dropped decode from 55.8 to 42.5 tokens/s, and what that meant for routing. |
| [Real-Time Voice AI Receptionist](https://github.com/nodnarbrox/voice-ai-receptionist) | How I fixed choppy speech and kept call summaries through service failures. |
| [REST MCP](https://github.com/nodnarbrox/rest-mcp) | Source and tests for allowlisted API tools, write previews, and readback verification. |

[Full project portfolio](projects.md) · [LinkedIn](https://www.linkedin.com/in/brandon-davis-072592169)

Marion, Ohio · Open to U.S. remote roles in inference, applied AI, and forward-deployed engineering.
