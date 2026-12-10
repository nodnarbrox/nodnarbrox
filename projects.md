# Engineering projects | Brandon Davis

## GPU and inference systems

### UEFI GPU driver and LLM runtime

I directed and validated a Rust driver and inference application that brought up a passed-through RTX 3060 inside a KVM UEFI guest using signed NVIDIA GSP firmware. I worked through resource allocation, GPU memory, and command submission, including diagnosing a channel-allocation failure. A short-context Qwen2.5-1.5B Q8 comparison reached about 164 decode tokens/s, effectively tying a pinned stock llama.cpp run on the same GPU. The public code snapshot includes benchmark evidence and identifies the external inputs needed for a full build. [Source and measurements](https://github.com/nodnarbrox/uefi-gpu)

### FrontierSwarm distributed inference

I built and tested a coordinator and heterogeneous llama.cpp workers, including PCs, phones, and Android TV hardware. A controlled topology comparison put a two-node layer split alongside a single-node run. The measured split fell from 55.8 to 42.5 decode tokens/s, informing the choice to route independent requests to complete model workers. The published case study includes a numeric check for the historical results. [Case study](https://github.com/nodnarbrox/frontierswarm-case-study)

### Self-hosted llama.cpp server

I configured an OpenAI-compatible local serving endpoint and evaluated heterogeneous GPU placement with a Tesla M40 and RTX 3060. I tested Maxwell compatibility, layer-split configurations, and request concurrency. The historical write-up describes the hardware, warm benchmark, and five-prompt quality check. [Serving case study](https://github.com/nodnarbrox/selfhosted-llm-server)

## Applied AI and workflow integration

### Garage manual assistant and model evaluation

The assistant matches equipment and evidence before presenting an excerpt. The public lab checks citations, exact quotes, and abstention with 12 fictional examples and no model download. A separate historical LFM2.5-8B-A1B experiment compared complete outputs across eight paired runs, averaging 57.125 and 61.375 passing tasks out of 80 for baseline and edited checkpoints respectively. The public lab includes the historical run totals and an optional comparison client for supplied model servers. [Runnable demo](https://github.com/nodnarbrox/garage-llm-grounding) · [Write-up](https://www.linkedin.com/pulse/llm-hallucination-checks-garage-door-manual-assistant-brandon-davis-kflrc/)

### Luxurious Computers AI sales agent

I integrated a storefront assistant with Shopify cart data and Messenger, added persisted session context, and built server-side checks for proposed price and product details. A key workflow keeps the chat answer and the product card tied to the same verified product data. The public repository documents architecture and responsibilities. [Sales agent case study](https://github.com/nodnarbrox/ai-sales-agent)

### Real-time voice AI receptionist

I built voice workflows that connect streaming transcription, model responses, incremental speech synthesis, and telephony. I addressed choppy speech with filtering and pacing, and added local writes and retries to retain call summaries through service failures. The public repository documents the browser and telephone architecture. [Voice system case study](https://github.com/nodnarbrox/voice-ai-receptionist)

### REST MCP

I built a configurable MCP server that turns selected REST endpoints into assistant tools. A proposed write can be previewed and confirmed, and configured readback compares the recorded state with the requested change. The public code includes a ClickUp configuration example and an end-to-end test suite using a local mock API. [Code and tests](https://github.com/nodnarbrox/rest-mcp)

## Streaming and tooling

### Beam streaming performance

I measured Android TV streaming at source readiness, the verified first frame, and actual player stalls. In the controlled test, limiting startup priority at the file tail reduced mean time to a verified frame from 37.65 to 28.88 seconds across two runs per configuration. On a varying live source, similar candidate readiness times of 16.17 and 16.19 seconds were followed by frame times of 20.53 and 53.80 seconds. The short series exposed the measurement blind spot and left the live performance impact uncertain. In a separate player experiment, I also measured stall duration and held back a buffer policy that missed the release criterion. [Beam source preview](https://github.com/nodnarbrox/beam)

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
