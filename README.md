> **Upstream Attribution:** Vanthex English Edition of [QwenLM/Qwen-Agent](https://github.com/QwenLM/Qwen-Agent), originally developed by its upstream authors and distributed under the **Apache-2.0** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">Qwen-Agent — Vanthex English Edition</h1>

<p align="center">
  Python agent framework for function calling, tool orchestration, RAG document QA, code interpreter, and MCP.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

Qwen-Agent is an extensible Python framework for building instruction-following and tool-calling agents. It provides ready-to-use `Assistant` and `Agent` base classes alongside optional modules for Gradio web UI, RAG retrieval, sandboxed code execution, and MCP servers.

## Key Capabilities

- **Function Calling & MCP**: Register custom Python tools or connect standard MCP tool servers.
- **Code Interpreter**: Execute generated Python scripts for data analysis, charting, and math verification.
- **Long-Document RAG**: Built-in document chunking, retrieval, and question-answering pipelines.
- **Modular Optional Extras**: Install only the capabilities you need (`gui`, `rag`, `code_interpreter`, `mcp`).

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/Qwen-Agent.git
cd Qwen-Agent
```

### Installation & Setup

```bash
# Install full extras from source
pip install -e './[gui,rag,code_interpreter,mcp]'

# Or minimal core install
pip install -e .
```

### Basic Usage

Configure any OpenAI-compatible model endpoint (local vLLM/Ollama or cloud API) and run the sample scripts in [`examples/`](./examples/).

## License

Distributed under the **Apache-2.0** license. See [`LICENSE`](./LICENSE) for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
