---
layout: integration
name: Dealport
description: Query cited Records on 28M+ US private companies, 50-state property parcels, commercial buildings, and human principals from Haystack agents via Streamable HTTP MCP or Python tools.
authors:
    - name: Dealport
      socials:
        github: Dealport-HQ
pypi: https://pypi.org/project/mcp-haystack/
repo: https://github.com/Dealport-HQ/dealport
type: Tool Integration
report_issue: https://github.com/Dealport-HQ/dealport/issues
version: Haystack 2.0
toc: true
mcp: true
---

### **Table of Contents**

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

**[Dealport](https://dealport.com)** (`com.dealport/dealport` `v0.1.7`) is the SMB knowledge layer for agents and humans across **28M+ US private companies**, **160M+ 50-state property parcels**, commercial buildings, and the human principals behind them, backed by primary public filings (state corporate registries, UCC filings, Medicare and CMS cost reports, state health and trade licenses, SEC Form ADV, property and mortgage deeds, and cached company websites).

Haystack agents can connect to Dealport over **Streamable HTTP MCP** (`https://app.dealport.com/api/mcp`, `47` MCP tools) using `mcp-haystack`'s `MCPToolset`, or bind typed zero-dependency Python callables from [`Dealport-HQ/dealport`](https://github.com/Dealport-HQ/dealport) (`dealport.tools.as_callables`) via `haystack.tools.Tool.from_function`.

Every Dealport account starts with a **$5.00 free USD balance** on pay-as-you-go rates:
- `$0.00` for market sizing (`preview_companies` and `preview_market_records`), CSV matching, Project annotations, and 30-day repeat reads
- `$0.01` to open a Record or company website pages
- `$0.03` for a 50-state parcel lookup (`lookup_property`)
- `$0.05` for a Playbook check or NYC building owner lookup
- `$0.09` for a verified human owner or LLC principal hit (`$0.00` on miss)
- `$0.50` for deep company research
- `$0.02` per email sent by **Avery** (Dealport's AI outreach specialist, who always discloses she is an AI) and `$25.00` for an accepted double-opt-in Warm Yes introduction

See [app.dealport.com/llms.txt](https://app.dealport.com/llms.txt) and [dealport.com/docs](https://dealport.com/docs) for full API and tool documentation.

## Installation

To connect over Streamable HTTP MCP with `MCPToolset`:

```bash
pip install haystack-ai mcp-haystack
```

Or install the zero-dependency official Dealport Python SDK and CLI from GitHub:

```bash
pip install haystack-ai "dealport @ git+https://github.com/Dealport-HQ/dealport.git#subdirectory=python"
```

Create a scoped API key at [app.dealport.com/connect?tab=keys](https://app.dealport.com/connect?tab=keys) and export `DP_API_KEY`:

```bash
export DP_API_KEY="dp_live_..."
```

## Usage

### Connect via Streamable HTTP MCP (`MCPToolset`)

```python
from haystack.components.agents import Agent
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage
from haystack.utils import Secret
from haystack_integrations.tools.mcp import MCPToolset, StreamableHttpServerInfo

server_info = StreamableHttpServerInfo(
    url="https://app.dealport.com/api/mcp",
    token=Secret.from_env_var("DP_API_KEY"),
)

toolset = MCPToolset(
    server_info=server_info,
    tool_names=[
        "preview_companies",
        "search_companies",
        "get_record",
        "lookup_property",
        "resolve_llc_owner",
    ],
    eager_connect=True,
)

try:
    agent = Agent(
        chat_generator=OpenAIChatGenerator(model="gpt-4o-mini"),
        tools=toolset,
    )
    response = agent.run(
        messages=[
            ChatMessage.from_user(
                "Use preview_companies to count independent commercial HVAC contractors "
                "(NAICS 238220) in Ohio with at least 15 employees, and summarize 3 sample companies."
            )
        ]
    )
    print(response["last_message"].text)
finally:
    toolset.close()
```

### Use Typed Python Callables (`dealport.tools`)

Pass `include_paid=False` to restrict a Haystack agent strictly to `$0.00` sizing, matching, and Project annotation tools:

```python
from dealport import Dealport
from dealport.tools import as_callables
from haystack.tools import Tool

dp = Dealport()  # reads DP_API_KEY or ~/.config/dealport/credentials.json
tools = [Tool.from_function(fn) for fn in as_callables(dp, include_paid=False)]

preview_tool = next(t for t in tools if t.name == "preview_companies")
print(preview_tool.invoke(state="OH", naics=["238220"], min_employees=15, independent=True))
```

## License

The [`dealport`](https://github.com/Dealport-HQ/dealport) SDK, CLI, and tool adapters are distributed under the [MIT](https://spdx.org/licenses/MIT.html) license, and `mcp-haystack` is distributed under the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.
