# Engineering projects | Brandon Davis

## GPU and inference systems

### UEFI GPU driver and LLM runtime

The GPU firmware rejected a channel-allocation request even when the field values matched a working driver. I traced the failure to an eight-byte difference in the serialized layout and verified that the corrected request let the GPU schedule work. The resulting Rust runtime generated text from a 177B model on an RTX 3060 12 GB with CPU and VRAM caches and SSD-backed weights. The two archived outputs pooled at 1.91 warm decode tokens/s. The GPU was passed through to a KVM guest running UEFI. [177B output and timing evidence](https://github.com/nodnarbrox/uefi-gpu/blob/main/docs/FRONTIER-177B.md)

In a separate test, the short-context Qwen2.5-1.5B Q8 workload reached about 164 decode tokens/s, effectively tying a pinned stock llama.cpp comparison. The public source includes the requirements and external inputs for a full build. [Source and comparison](https://github.com/nodnarbrox/uefi-gpu)

### FrontierSwarm distributed inference

Could a second device make one generation faster? In the measured small-model setup, splitting layers across two nodes dropped decode from 55.8 to 42.5 tokens/s. That changed how I designed the coordinator. Independent requests could go to complete llama.cpp workers on PCs, phones, or Android TV hardware. The case study includes a script that recomputes the reported ratios. [Case study](https://github.com/nodnarbrox/frontierswarm-case-study)

### Self-hosted llama.cpp server

I configured an OpenAI-compatible local serving endpoint and evaluated heterogeneous GPU placement with a Tesla M40 and RTX 3060. I tested Maxwell compatibility, layer-split configurations, and request concurrency. The historical write-up describes the hardware, warm benchmark, and five-prompt quality check. [Serving case study](https://github.com/nodnarbrox/selfhosted-llm-server)

## Applied AI and workflow integration

### Garage manual assistant and model evaluation

The assistant matches equipment and evidence before presenting an excerpt. The public lab checks citations, exact quotes, and abstention with 12 fictional examples and no model download. A separate historical LFM2.5-8B-A1B experiment compared complete outputs across eight paired runs, averaging 57.125 and 61.375 passing tasks out of 80 for baseline and edited checkpoints respectively. The public lab includes the historical run totals and an optional comparison client for supplied model servers. [Runnable demo](https://github.com/nodnarbrox/garage-llm-grounding) · [Write-up](https://www.linkedin.com/pulse/llm-hallucination-checks-garage-door-manual-assistant-brandon-davis-kflrc/)

### Luxurious Computers AI sales agent

The chat answer and product card could each look plausible while quoting different prices. I built server-side checks for product claims and kept the storefront response tied to verified product data. The same workflow used Shopify cart context, persisted sessions, and Messenger integration. [Sales agent case study](https://github.com/nodnarbrox/ai-sales-agent)

### Real-time voice AI receptionist

I built voice workflows that connect streaming transcription, model responses, incremental speech synthesis, and telephony. I addressed choppy speech with filtering and pacing, and added local writes and retries to retain call summaries through service failures. The public repository documents the browser and telephone architecture. [Voice system case study](https://github.com/nodnarbrox/voice-ai-receptionist)

### REST MCP

I built a configurable MCP server that turns selected REST endpoints into assistant tools. A proposed write can be previewed and confirmed, and configured readback compares the recorded state with the requested change. The public code includes a ClickUp configuration example and an end-to-end test suite using a local mock API. [Code and tests](https://github.com/nodnarbrox/rest-mcp)

## Streaming and tooling

### Beam streaming performance

The candidate reported readiness at about 16 seconds in both live trials. One verified frame arrived at 20.53 seconds. The other took 53.80 seconds. A readiness-only metric would have hidden the difference.

![Controlled and live trials show separate intervals for readiness and the verified frame.](assets/beam-ready-vs-frame.png)

The controlled fixture improved from 37.65 to 28.88 seconds on average with two runs per configuration. The varying live source left the performance impact uncertain. A separate test showed why I also tracked stall time. One run with five stalls lost 125.57 seconds, while a run with six stalls lost 29.59 seconds. I held the buffer option out of production after it missed the stall-time release criterion. [Beam source preview](https://github.com/nodnarbrox/beam)

### PlexBeam remote transcoding

I worked on sending supported video transcoding jobs from Plex or Jellyfin to a remote GPU worker, preserving local transcoding as a fallback. The public package contains the architecture overview and a read-only Linux compatibility checker for existing media-server installations. [Public guide and checker](https://github.com/nodnarbrox/plexbeam-cartridge)

### Browser automation contributions

I contributed local file attachment support using the Chrome DevTools Protocol and consolidated MCP tool definitions to address API tool-reference errors. These are specific contributions to an existing project. [Upload commit](https://github.com/nodnarbrox/open-claude-in-chrome/commit/2d9b48bf483d) · [Tool consolidation commit](https://github.com/nodnarbrox/open-claude-in-chrome/commit/926af7d7df76)

### Claude Code context cache

I published a local context cache with session hooks, project-scoped storage, and MCP commands for inspecting and updating saved context. [Source and documentation](https://github.com/nodnarbrox/claude-context-cache)

### Android background speech-to-text

I contributed Kotlin changes to a Flutter background speech-to-text plugin, including work on its speech feedback provider and plugin integration. [Contribution commit](https://github.com/nodnarbrox/background_stt/commit/bf5aa5f9accb)

### Fast Edit Mode

I published an early code-editing prototype that combines a web interface with model-assisted code analysis and editing. [Prototype source](https://github.com/nodnarbrox/Fast_Edit_Mode)
