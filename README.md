# Microsoft Foundry: agent notebooks

**Study workspace for building agents on Microsoft Foundry (Azure AI Foundry): Agent Service tools, the Microsoft Agent Framework, agent-to-agent (A2A) messaging, MCP and multi-agent workflows.**

Learning repo: notebooks, scripts and lab notes from working through the Microsoft Foundry labs by [kuljotSB/MicrosoftFoundry](https://github.com/kuljotSB/MicrosoftFoundry) (credit to the original author), run and adapted in my own Azure setup. Each folder covers one feature.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?logo=microsoftazure&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Contents

| Folder | What it covers |
|---|---|
| `GettingStarted/` | Chat completions against a Foundry project and against catalog models |
| `AgentService/` | Foundry Agent Service: first agent run, Azure AI Search RAG, Code Interpreter, web search, browser automation, OpenAPI tool, MCP server tool, memories, multiple tools, service-principal auth |
| `MicrosoftAgentFramework/` | Microsoft Agent Framework: cloud agent and local Azure OpenAI agent, MCP tool, structured output, sequential and parallel workflows (with DevUI tracing scripts) |
| `A2A/` | Agent-to-agent protocol: hello-world client/server, Foundry agent behind A2A, streaming, A2A + MCP, A2A inside an Agent Framework workflow, A2A server for Azure Container Apps |
| `Multi-Agent-Workflows/` | Lab notes for agent chat systems and a sequential multi-agent workflow (YAML definition) |
| `Multi-Modal-Apps/` | Invoice extraction (Document Intelligence) and PII text redaction (Azure AI Language) |
| `FoundryIQ/` | Foundry IQ knowledge base over Blob Storage and SharePoint documents |
| `AI_Gateway/` | Lab notes and a small MCP server: deploy to Azure Container Apps and put it behind Azure API Management with a rate-limiting policy |

## Running a notebook

1. Create a Foundry project and deploy a model in the Azure portal.
2. `pip install -r A2A/requirements.txt` (or the packages imported at the top of the notebook you open) and sign in with `az login`.
3. Fill in the `.env` file in that folder (project endpoint, model deployment name, and any connection names it lists). The committed `.env` files are empty templates: keep your real values out of git.
4. Run the cells in order.

## Status

Study and reference material, updated as I work through new Foundry features. Not a packaged application.
