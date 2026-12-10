# Google ADK Overview
## Building Production-Grade Agents with Google's Agent Development Kit

> **Audience:** Engineers who have built ad-hoc LLM agents (the OpenAI tool-calling loop, a custom session store, hand-rolled multi-agent orchestration) and want a framework that handles all that infrastructure declaratively.
> **Prerequisites:** Familiarity with the OpenAI / Anthropic tool-calling loop. Helpful but not required: [`mcp_deep_dive.md`](../../m1_mcp/notes/mcp_deep_dive.md) for the protocol ADK speaks via `McpToolset`.
> **Read this after:** Running at least `adk web m2_adk_multiagents/adk_demos/` and trying demos d01–d06.
> **Read this next:** [`a2a_protocols.md`](a2a_protocols.md) for the protocol layer that exposes ADK agents over the network. [`adk_quick_reference.md`](adk_quick_reference.md) is the one-page lookup for the constructs covered here.
>
> **TL;DR:**
> 1. **ADK is opinionated infrastructure for LLM agents.** Sessions, memory, streaming, multi-agent orchestration, tool integration — all declarative. You write `root_agent = LlmAgent(...)` and ADK gives you a runtime.
> 2. **Four primitives you'll touch every day:** `LlmAgent` (the agent), `Runner` (the loop), `SessionService` (memory), and some toolset (usually `McpToolset`). Workflow agents — `SequentialAgent`, `ParallelAgent`, `LoopAgent` — and callbacks compose on top.
> 3. **`adk web` runs everything.** It auto-discovers agents from package structure, creates Runner + Session for you, gives you a chat UI with event stream, and (with `--a2a`) exposes each agent that has an `agent.json` as an A2A network service, serving that file as its Agent Card.

See also: [A2A Protocols](a2a_protocols.md) for the protocol layer that lets ADK agents talk to other agents.

---

## Table of Contents

1. [What Is Google ADK?](#1-what-is-google-adk)
2. [ADK vs Building From Scratch](#2-adk-vs-building-from-scratch)
3. [Core Components](#3-core-components)
4. [Agent Types in ADK](#4-agent-types-in-adk)
5. [Tool Integration in ADK](#5-tool-integration-in-adk)
6. [MCP Integration in ADK](#6-mcp-integration-in-adk)
7. [Session and Memory Management](#7-session-and-memory-management)
8. [The Agent Lifecycle](#8-the-agent-lifecycle)
9. [Multi-Agent in ADK](#9-multi-agent-in-adk)
10. [Model Provider Choices in ADK](#10-model-provider-choices-in-adk)
11. [Our ADK Implementation](#11-our-adk-implementation)
12. [ADK vs Plain Python](#12-adk-vs-plain-python)
13. [Common Misconceptions](#13-common-misconceptions)

**Part II — ADK Internals**
14. [Workflow Agents in Depth (`SequentialAgent`, `ParallelAgent`, `LoopAgent`)](#14-workflow-agents-in-depth)
15. [`AgentTool` — Treating an Agent as a Function](#15-agenttool--treating-an-agent-as-a-function)
16. [`ToolContext`, Scoped State, and Artifacts](#16-toolcontext-scoped-state-and-artifacts)
17. [Callbacks (`before_model`, `before_tool`, `after_tool`, `after_agent`)](#17-callbacks)
17.5. [The `submit_decision` Pattern — Structured Signals over Free Text](#175-the-submit_decision-pattern--structured-signals-over-free-text)
18. [Events, Actions, and Escalation](#18-events-actions-and-escalation)
19. [Authentication and Credentials](#19-authentication-and-credentials)
20. [Agent Discovery — The `adk web` Convention](#20-agent-discovery--the-adk-web-convention)
21. [ADK ↔ A2A Integration](#21-adk--a2a-integration)
22. [Putting It All Together — How the Workshop Uses These](#22-putting-it-all-together)

---

## 1. What Is Google ADK?

**Google ADK (Agent Development Kit)** is Google's open-source Python framework for building AI agents, released in early 2025. It provides a production-grade, opinionated structure for:

- Defining agents with tools
- Managing agent sessions and memory
- Integrating with MCP servers
- Running agents with proper lifecycle management
- Building multi-agent systems

### ADK in the AI Ecosystem

```
AI AGENT FRAMEWORKS (2025):

┌──────────────────────────────────────────────────────────────┐
│                    ORCHESTRATION LAYER                       │
│  ADK workflow agents (Sequential / Parallel / Loop)          │
│  Custom orchestrators built on top of agent frameworks       │
└──────────────────────────────────────────────────────────────┘

┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   GOOGLE ADK    │  │  OPENAI AGENTS  │  │   LANGCHAIN     │
│                 │  │  (Swarm, etc.)  │  │   AGENTS        │
│ Framework for   │  │                 │  │                 │
│ production      │  │ OpenAI-centric  │  │ General         │
│ agents          │  │ agent patterns  │  │ purpose         │
│                 │  │                 │  │                 │
│ Best with:      │  │ Best with:      │  │ Best with:      │
│ MCP + tool-use  │  │ GPT models      │  │ Any model       │
└────────┬────────┘  └─────────────────┘  └─────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                     MODEL LAYER                             │
│  OpenAI / Gemini / other provider-supported models         │
└─────────────────────────────────────────────────────────────┘
```

### Why ADK Matters

Google ADK represents Google's vision for how production agents should be built:
1. **Standardized structure** — consistent patterns across teams
2. **Built-in MCP support** — first-class MCP tool integration
3. **Session management** — agents remember conversations
4. **Multi-agent** — agents can delegate to sub-agents
5. **Deployment-ready** — designed to run on Google Cloud

---

## 2. ADK vs Building From Scratch

Let's compare what you'd write without ADK vs with ADK.

### Without ADK (From Scratch)

```python
# You have to build EVERYTHING yourself

import json
import asyncio
from openai import AsyncOpenAI  # or any LLM client

class AgentFromScratch:
    def __init__(self):
        self.client = AsyncOpenAI()
        self.conversation_history = []
        self.tools = {}
        self.session_data = {}  # you implement this

    def register_tool(self, name: str, func, schema: dict):
        self.tools[name] = {"func": func, "schema": schema}

    async def run(self, user_message: str) -> str:
        self.conversation_history.append({"role": "user", "content": user_message})

        while True:
            # Call LLM
            response = await self.client.chat.completions.create(
                model="openai/gpt-6-luna",
                messages=self.conversation_history,
                tools=[t["schema"] for t in self.tools.values()]
            )

            choice = response.choices[0]

            # Check if done
            if choice.finish_reason == "stop":
                answer = choice.message.content
                self.conversation_history.append({"role": "assistant", "content": answer})
                return answer

            # Handle tool calls
            if choice.finish_reason == "tool_calls":
                self.conversation_history.append(choice.message)

                for tool_call in choice.message.tool_calls:
                    tool_name = tool_call.function.name
                    tool_args = json.loads(tool_call.function.arguments)

                    # Execute the tool (you implement all error handling)
                    try:
                        result = await self.tools[tool_name]["func"](**tool_args)
                    except Exception as e:
                        result = {"error": str(e)}

                    self.conversation_history.append({
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": json.dumps(result)
                    })

    # You also need to implement:
    # - Session persistence
    # - Memory management
    # - Multi-agent delegation
    # - MCP integration
    # - Streaming
    # - Error recovery
    # - Observability
```

### With ADK

```python
# ADK handles all the infrastructure

from google.adk.agents import LlmAgent
from google.adk.tools import FunctionTool
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService

# 1. Define your tools (ADK converts these to LLM-compatible format)
def get_market_price(address: str) -> dict:
    """Get market price for a property."""
    return {"list_price": 485000, "estimated_value": 462000}

# 2. Create the agent (one clean definition)
agent = LlmAgent(
    name="buyer_agent",
    model="openrouter/openai/gpt-6-luna",
    description="A real estate buyer agent",
    instruction="You are a buyer agent. Your goal is to purchase the property at the best price.",
    tools=[FunctionTool(get_market_price)]
    # ADK handles: conversation history, tool calling loop, error handling
)

# 3. Run it
session_service = InMemorySessionService()
runner = Runner(agent=agent, app_name="negotiation", session_service=session_service)
# ADK handles: sessions, memory, streaming, multi-turn conversations
```

**The difference**: ADK turns ~100 lines of boilerplate into ~15 lines of agent definition.

---

## 3. Core Components

ADK has five core components that work together:

```
┌──────────────────────────────────────────────────────────────────┐
│                     YOUR APPLICATION                             │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      RUNNER                                      │
│  Orchestrates agent execution. Takes user messages,              │
│  invokes agents, returns responses. Main entry point.            │
└────────┬────────────────────────────────────────────┬────────────┘
         │                                            │
         ▼                                            ▼
┌─────────────────────┐                   ┌──────────────────────┐
│     AGENT           │                   │   SESSION SERVICE    │
│                     │                   │                      │
│  LlmAgent:          │                   │  Manages state       │
│  • model            │                   │  across turns.       │
│  • instruction      │                   │  Options:            │
│  • tools            │◄──────────────────│  • InMemory          │
│  • sub_agents       │    session state  │  • Vertex AI         │
│                     │                   │  • Custom            │
└──────────┬──────────┘                   └──────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────┐
│                         TOOLS                                    │
│                                                                  │
│  FunctionTool    McpToolset    AgentTool    BuiltInTools          │
│  (Python func)   (MCP server) (sub-agent)  (code exec, etc.)     │
└──────────────────────────────────────────────────────────────────┘
```

### Component 1: Agent (LlmAgent)

```python
from google.adk.agents import LlmAgent

agent = LlmAgent(
    # Identity
    name="buyer_agent",                    # Unique identifier
    description="Real estate buyer",       # For sub-agent discovery

    # Intelligence
    model="openrouter/openai/gpt-6-luna",                # Provider-style model id in this workshop
    instruction="""
        You are a buyer agent representing a client who wants to purchase
        742 Evergreen Terrace, Austin, TX 78701.

        Your client's constraints:
        - Maximum budget: $460,000
        - Wants inspection contingency
        - Can close in 30-45 days

        Your strategy:
        1. Always check market data before making offers
        2. Start at 12% below asking price
        3. Increase offers in 2-3% increments
        4. Walk away if seller won't go below $460,000
    """,

    # Capabilities
    tools=[pricing_tool, discount_tool],   # Tools this agent can use
    sub_agents=[research_agent],           # Agents this agent can delegate to

    # Behavior
    output_key="buyer_response",           # Key for storing output in session
)
```

### Component 2: Runner

The execution engine — processes one turn at a time.

```python
from google.adk.runners import Runner

runner = Runner(
    agent=root_agent,              # The top-level agent
    app_name="real_estate_nego",   # Application identifier
    session_service=session_service
)

# Running the agent
async def run_agent(message: str, session_id: str, user_id: str):
    from google.adk.types import Content, Part

    content = Content(parts=[Part(text=message)])

    async for event in runner.run_async(
        user_id=user_id,
        session_id=session_id,
        new_message=content
    ):
        # Stream events
        if event.is_final_response() and event.content:
            return event.content.parts[0].text
```

### Component 3: Session Service

The memory store — persists conversation history and state across turns.

**Runner vs Session — the key distinction:**

| | Runner | Session |
|---|---|---|
| What it is | Execution engine — runs one turn | Memory store — persists across all turns |
| Lifespan | Transient (one message in, events out) | Persistent (survives across entire conversation) |
| State | Reads state at start, writes back at end | Holds the state dict |
| Stored in session.db? | No | Yes (`sessions` + `events` tables) |

The Runner is stateless — it processes one message and is done. The Session
is what gives an agent memory. You could run the same Runner against different
sessions (different users, different conversations).

In `adk web`, both are created automatically. You only manage them manually
when writing standalone scripts.

```python
from google.adk.sessions import InMemorySessionService

# Development: in-memory (lost on restart)
session_service = InMemorySessionService()

# Create a session
session = await session_service.create_session(
    app_name="real_estate_nego",
    user_id="user_001",
    session_id="neg_001",
    state={"initial_budget": 460000}  # Initial state
)

# Get existing session
session = await session_service.get_session(
    app_name="real_estate_nego",
    user_id="user_001",
    session_id="neg_001"
)
```

---

## 4. Agent Types in ADK

### LlmAgent (Most Common)

The standard agent type. Uses a provider-supported LLM for reasoning.

```python
from google.adk.agents import LlmAgent

buyer = LlmAgent(
    name="buyer",
    model="openrouter/openai/gpt-6-luna",
    instruction="...",
    tools=[...]
)
```

### SequentialAgent

Runs a list of sub-agents in order. Useful for pipeline workflows.

```python
from google.adk.agents import SequentialAgent

research_pipeline = SequentialAgent(
    name="research_pipeline",
    description="Research pipeline for property analysis",
    sub_agents=[
        market_research_agent,    # Runs first
        comparable_analysis_agent, # Runs second
        recommendation_agent,     # Runs third
    ]
)
```

### ParallelAgent

Runs sub-agents concurrently. Useful when tasks are independent.

```python
from google.adk.agents import ParallelAgent

parallel_research = ParallelAgent(
    name="parallel_research",
    description="Run multiple research tasks concurrently",
    sub_agents=[
        property_value_agent,    # Runs simultaneously
        neighborhood_agent,      # Runs simultaneously
        market_trend_agent,      # Runs simultaneously
    ]
    # All three run at the same time — much faster than sequential!
)
```

### LoopAgent

Runs a sub-agent in a loop until a condition is met.

```python
from google.adk.agents import LoopAgent

negotiation_loop = LoopAgent(
    name="negotiation_loop",
    description="Negotiation loop until agreement or max rounds",
    sub_agents=[negotiation_round_agent],
    max_iterations=5,  # Our max_rounds = 5
)
```

In this repo, orchestration for Module 2 is handled by the `negotiation_agents/negotiation/agent.py` `LoopAgent`, which wraps a `SequentialAgent(buyer → seller)`. The buyer and seller communicate via session state (`output_key` / `{placeholder}`).

To see these workflow agents live:
```bash
adk web m2_adk_multiagents/adk_demos/   # demos d04–d06 show sequential/parallel/loop
adk web m2_adk_multiagents/negotiation_agents/   # the full negotiation orchestration
```

---

## 5. Tool Integration in ADK

ADK supports multiple tool types that can all be mixed in a single agent.

### FunctionTool (Python Functions)

```python
from google.adk.tools import FunctionTool

def check_buyer_budget(proposed_price: float, buyer_budget: float) -> dict:
    """
    Check if a proposed price is within the buyer's budget.

    Args:
        proposed_price: The price being considered
        buyer_budget: The buyer's maximum budget

    Returns:
        Budget analysis with recommendation
    """
    difference = proposed_price - buyer_budget
    within_budget = proposed_price <= buyer_budget

    return {
        "within_budget": within_budget,
        "difference": abs(difference),
        "recommendation": "Proceed" if within_budget else "Walk away or counter lower",
        "remaining_budget": buyer_budget - proposed_price if within_budget else 0
    }

# Wrap as ADK tool
budget_tool = FunctionTool(check_buyer_budget)
# ADK automatically generates JSON schema from the docstring and type hints
```

### Built-in Tools

ADK provides several built-in tools:

```python
from google.adk.tools.built_in import (
    google_search,        # Google Search
    code_execution,       # Execute Python code
    vertex_ai_search,     # Search Vertex AI data stores
)

agent = LlmAgent(
    name="research_agent",
    model="openrouter/openai/gpt-6-luna",
    tools=[google_search, code_execution]  # Built-in tools, no configuration needed
)
```

### AgentTool (Agent-as-Tool)

One agent can use another agent as a tool:

```python
from google.adk.tools import AgentTool

# Define a specialist agent
property_research_agent = LlmAgent(
    name="property_research",
    model="openrouter/openai/gpt-6-luna",
    instruction="Research properties and provide detailed analysis.",
    tools=[pricing_mcp_tool, google_search]
)

# Use specialist as a tool in main agent
buyer_agent = LlmAgent(
    name="buyer",
    model="openrouter/openai/gpt-6-luna",
    instruction="You are a buyer agent. Use property_research when you need market data.",
    tools=[
        AgentTool(agent=property_research_agent),  # Delegate to specialist
        budget_tool,
        offer_tool,
    ]
)
```

---

## 6. MCP Integration in ADK

This is one of ADK's most powerful features — first-class MCP support via `McpToolset`.

### Using stdio MCP Servers

```python
from google.adk.tools.mcp_tool.mcp_toolset import (
    McpToolset,
    StdioServerParameters,
    StreamableHTTPConnectionParams,
)

async def create_buyer_with_mcp():
    """Create a buyer agent with MCP tools from our pricing server."""

    # Connect to our pricing MCP server
    pricing_toolset = McpToolset(
        connection_params=StdioServerParameters(
            command="python",
            args=["m1_mcp/pricing_server.py"],
            # env={"SOME_API_KEY": "..."}  # Pass env vars to the MCP server
        )
    )

    # Connect to GitHub's hosted MCP server (for market research) over Streamable HTTP
    github_toolset = McpToolset(
        connection_params=StreamableHTTPConnectionParams(
            url="https://api.githubcopilot.com/mcp/readonly",
            headers={"Authorization": f"Bearer {os.environ['GITHUB_TOKEN']}"},
        )
    )

    # Initialize tools from both servers
    # ADK handles the connection lifecycle
    async with pricing_toolset, github_toolset:
        pricing_tools = await pricing_toolset.get_tools()
        github_tools = await github_toolset.get_tools()

        agent = LlmAgent(
            name="buyer_agent",
            model="openrouter/openai/gpt-6-luna",
            instruction="You are a real estate buyer...",
            tools=[*pricing_tools, *github_tools]
            # Agent now has access to ALL tools from BOTH MCP servers!
        )

        return agent
```

### Using SSE MCP Servers

```python
from google.adk.tools.mcp_tool.mcp_toolset import McpToolset, SseServerParams

# Start pricing server in SSE mode first:
# python m1_mcp/pricing_server.py --sse --port 8001

pricing_toolset = McpToolset(
    connection_params=SseServerParams(
        url="http://localhost:8001/sse"
    )
)
```

### How ADK + MCP Works Together

```
┌─────────────────────────────────────────────────────────────────┐
│                    BUYER AGENT (ADK LlmAgent)                  │
│                                                                 │
│  Instruction: "You are a buyer agent for 742 Evergreen..."      │
│  Model: openrouter/openai/gpt-6-luna                                            │
│                                                                 │
│  Available Tools (from MCP):                                    │
│    • get_market_price(address, property_type)                   │
│    • calculate_discount(base_price, market_condition)           │
│    • [auto-discovered from MCP server]                          │
│                                                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ When the model decides to call a tool:
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      McpToolset                                 │
│                                                                 │
│  Receives: {"tool": "get_market_price",                         │
│             "args": {"address": "742 Evergreen..."}}            │
│                                                                 │
│  Translates to MCP protocol:                                    │
│  {"method": "tools/call", "params": {"name": "get_market_price" │
│   "arguments": {"address": "742 Evergreen..."}}}                │
│                                                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │ stdio/SSE transport
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                  PRICING MCP SERVER                             │
│                  (pricing_server.py)                            │
│                                                                 │
│  Executes: get_market_price("742 Evergreen...", "single_family") │
│  Returns:  {"list_price": 485000, "estimated_value": 462000...} │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Session and Memory Management

ADK has a sophisticated session system that enables agents to maintain state across turns.

### Session State

```python
# Session state persists across multiple agent calls in the same session
session = await session_service.create_session(
    app_name="negotiation",
    user_id="buyer_001",
    session_id="neg_session_001",
    state={
        "round_number": 0,
        "current_offer": 425000,
        "negotiation_history": [],
        "buyer_budget": 460000,
    }
)

# State is accessible within agent via context
# And can be updated between turns
```

### Memory Types in ADK

```
SHORT-TERM MEMORY (within a session):
  • Conversation history (all messages in this session)
  • Tool call results (what tools returned)
  • Session state (dict you can read/write)
  • Managed automatically by ADK Runner

LONG-TERM MEMORY (across sessions):
  • Requires VertexAI Memory Bank or custom implementation
  • Agent can "remember" things from previous sessions
  • Example: "This buyer previously walked away at $458K"

IN-CONTEXT MEMORY (within one turn):
  • The agent's current context window
  • All messages from this turn's conversation
  • Tool results from this turn
```

### Accessing Session State in Tools

```python
from google.adk.tools.tool_context import ToolContext

def update_negotiation_round(
    new_offer: float,
    tool_context: ToolContext  # ADK injects this automatically
) -> dict:
    """
    A tool that also updates session state.
    ADK passes ToolContext as a special parameter — don't include in schema.
    """
    # Read from session state
    current_round = tool_context.state.get("round_number", 0)
    history = tool_context.state.get("negotiation_history", [])

    # Update session state
    tool_context.state["round_number"] = current_round + 1
    tool_context.state["current_offer"] = new_offer
    tool_context.state["negotiation_history"] = history + [{
        "round": current_round + 1,
        "offer": new_offer
    }]

    return {
        "round": current_round + 1,
        "offer": new_offer,
        "history_length": len(history) + 1
    }
```

---

## 8. The Agent Lifecycle

Understanding the ADK agent lifecycle helps debug production issues.

```
1. INITIALIZATION
   ─────────────────
   • Agent is created with LlmAgent(...)
   • Tools are registered
   • MCP connections established (if McpToolset used)
   • Session service is set up

2. SESSION CREATION
   ──────────────────
   • session_service.create_session(...)
   • Initial state is stored
   • Session ID is generated

3. TURN START
   ────────────
   • runner.run_async(user_id, session_id, new_message)
   • ADK loads session state
   • ADK assembles context (system prompt + history + state)

4. AGENT REASONING LOOP
   ──────────────────────
    • ADK sends assembled context to the model
    • The model returns either:
     a) Final text response → go to step 6
     b) Tool call request → go to step 5

5. TOOL EXECUTION
   ─────────────────
    • ADK receives tool call from the model
   • ADK validates arguments against schema
   • ADK executes the tool function
   • ADK adds result to conversation context
   • Go back to step 4 (another LLM call with tool result)

6. TURN END
   ──────────
   • Final response is assembled
   • Conversation history is updated in session
   • Session state is saved
   • Events are emitted to the caller

7. CLEANUP
   ─────────
   • MCP connections closed (if context manager used)
   • Runner disposes resources (on shutdown)
```

---

## 9. Multi-Agent in ADK

ADK supports multi-agent systems through sub-agents and agent tools.

### Pattern 1: Hierarchical Sub-Agents

```python
# Specialist agents
property_researcher = LlmAgent(
    name="property_researcher",
    model="openrouter/openai/gpt-6-luna",
    description="Researches property market data and comparables",
    tools=[pricing_mcp_tools]
)

legal_advisor = LlmAgent(
    name="legal_advisor",
    model="openrouter/openai/gpt-6-luna",
    description="Reviews contract terms and conditions",
    tools=[legal_database_tool]
)

# Coordinator agent
buyer_coordinator = LlmAgent(
    name="buyer_coordinator",
    model="openrouter/openai/gpt-6-luna",
    instruction="""
        You coordinate the real estate purchase process.
        Delegate to specialist agents:
        - Use property_researcher for market data
        - Use legal_advisor for contract questions
        Make final negotiation decisions yourself.
    """,
    sub_agents=[property_researcher, legal_advisor]
)
```

### Pattern 2: Adversarial Multi-Agent (Our Simulator)

```python
# Two LlmAgents run independently, coordinated by the application

buyer_agent = LlmAgent(
    name="buyer",
    model="openrouter/openai/gpt-6-luna",
    instruction="You are a buyer agent. Goal: buy low.",
    tools=[pricing_tools]
)

seller_agent = LlmAgent(
    name="seller",
    model="openrouter/openai/gpt-6-luna",
    instruction="You are a seller agent. Goal: sell high.",
    tools=[pricing_tools, inventory_tools]
)

# Application coordinates them
class NegotiationCoordinator:
    def __init__(self):
        self.buyer_runner = Runner(agent=buyer_agent, ...)
        self.seller_runner = Runner(agent=seller_agent, ...)

    async def run_round(self, round_num: int, last_counter: str) -> tuple[str, str]:
        buyer_offer = await self.run_agent(self.buyer_runner, last_counter)
        seller_counter = await self.run_agent(self.seller_runner, buyer_offer)
        return buyer_offer, seller_counter
```

---

### Communication Mechanisms Between ADK Agents

> Source: [Google ADK — Multi-Agent Systems](https://google.github.io/adk-docs/agents/multi-agents/)

ADK provides three distinct ways for agents to communicate. Choosing the right one is an architectural decision:

#### 1. Shared Session State (Passive / Asynchronous)

The simplest pattern: agents read and write to `session.state`. No direct calls between agents — they just share a dictionary.

```python
# Agent 1 writes a result to session state (via output_key)
buyer_agent = LlmAgent(
    name="buyer",
    model="openrouter/openai/gpt-6-luna",
    instruction="Research the property and record your offer.",
    output_key="buyer_offer"   # LlmAgent auto-writes final response here
)

# Agent 2 reads it via template substitution
seller_agent = LlmAgent(
    name="seller",
    model="openrouter/openai/gpt-6-luna",
    instruction="The buyer has offered {buyer_offer}. Respond with a counter-offer.",
    output_key="seller_counter"
)
```

**Best for**: Sequential pipelines where Agent A's output feeds Agent B's input. Low coupling, easy to test.

#### 2. LLM-Driven Delegation (Dynamic / Transfer)

An `LlmAgent` can dynamically invoke another agent via a generated function call: `transfer_to_agent(agent_name='target')`. The ADK framework intercepts this, locates the target agent via `find_agent()`, and switches execution context.

```python
# The coordinator dynamically delegates based on what's needed
coordinator = LlmAgent(
    name="coordinator",
    model="openrouter/openai/gpt-6-luna",
    instruction="""
        You coordinate property research.
        - Use property_researcher for MLS data and comparable sales
        - Use legal_advisor for contract questions
        Only delegate, don't do research yourself.
    """,
    sub_agents=[property_researcher, legal_advisor]
    # The LLM decides WHEN and WHO to delegate to — no hardcoded routing
)
```

**Key requirement**: Sub-agents need clear `description` attributes so the coordinator's LLM can make intelligent routing decisions.

**Best for**: Dynamic workflows where the routing logic is complex or data-dependent and the LLM is better at deciding than hardcoded rules.

#### 3. Explicit Invocation (AgentTool)

Wrap an agent in `AgentTool` and add it to a parent agent's `tools` list. The parent LLM explicitly calls the sub-agent like a function call.

```python
from google.adk.tools import AgentTool

# Sub-agent is a specialist
valuation_agent = LlmAgent(
    name="valuation_specialist",
    description="Provides detailed property valuations using MLS data",
    tools=[pricing_mcp_tool, comparable_sales_tool]
)

# Parent uses sub-agent as a tool — explicit, not dynamic delegation
buyer_agent = LlmAgent(
    name="buyer",
    instruction="Use valuation_specialist to get property data before making offers.",
    tools=[
        AgentTool(agent=valuation_agent),  # Sub-agent called as a tool
        offer_submission_tool,
    ]
)
```

**How it works**: When the parent LLM generates a function call to `valuation_specialist`, ADK executes the sub-agent synchronously, captures its response, forwards any state/artifact changes to the parent, and returns the result as a tool output.

**Best for**: When you want predictable, explicit control over when a sub-agent is invoked — as opposed to the LLM deciding when to delegate.

---

### ADK Multi-Agent Patterns

> Source: [Google ADK — Multi-Agent Systems](https://google.github.io/adk-docs/agents/multi-agents/)

| Pattern | Structure | When to Use |
|---|---|---|
| **Coordinator/Dispatcher** | Central LLM routes to specialists via transfer or AgentTool | Complex tasks requiring different expertise per request |
| **Sequential Pipeline** | Agent A output -> Agent B input via `output_key` | Multi-step processes with clear data flow |
| **Parallel Fan-Out/Gather** | `ParallelAgent` fans out to concurrent specialists, synthesizer gathers | Independent research tasks that can run simultaneously |
| **Hierarchical Decomposition** | Multi-level trees of agents breaking down a problem | Very complex tasks that need recursive decomposition |
| **Generator-Critic** | Agent A drafts, Agent B reviews via state | Quality-sensitive output requiring review cycles |
| **Iterative Refinement** | `LoopAgent` with escalation signals until quality threshold met | Negotiation, code generation, writing tasks |

**In our workshop, we use two patterns:**
- **Declarative agents** (`negotiation_agents/buyer_agent/agent.py`, `seller_agent/agent.py`) — each is a `root_agent = LlmAgent(...)` with McpToolset
- **Orchestrated negotiation** (`negotiation_agents/negotiation/agent.py`) — a `LoopAgent` wrapping a `SequentialAgent(buyer → seller)` with `after_agent_callback` for termination

### Agent Hierarchy Design Principles

From the ADK docs:

1. **Single Parent Constraint**: An agent can only have one parent. Attempting to add the same agent as a sub-agent of two parents raises `ValueError`. This prevents ambiguous ownership.

2. **State-Driven Coordination**: Prefer passive state sharing (via `session.state` / `output_key`) over tight event coupling. Lower coupling = easier to test and debug.

3. **Clear Descriptions for Dynamic Routing**: If using LLM-driven delegation (`transfer_to_agent`), every sub-agent needs a clear `description`. This is what the coordinator's LLM reads to decide who to delegate to.

4. **Escalation Signals for Loop Termination**: In `LoopAgent`, termination is signaled by yielding an Event with `escalate=True`. This is cleaner than hardcoding termination conditions in loop logic.

---

## 10. Model Provider Choices in ADK

ADK supports multiple model providers. In this workshop's Module 2 implementation,
we configure ADK agents with provider-style OpenRouter model IDs (for example `openrouter/openai/gpt-6-luna`).

### Example Provider-Style IDs

```python
# OpenAI's gpt-6-luna, served through OpenRouter, via ADK provider-style id
model = "openrouter/openai/gpt-6-luna"

# Other provider-style ids are also possible when configured in your ADK environment
# (for example, Gemini provider ids).
```

### Practical takeaway for this repo

```
Framework layer:   Google ADK (agents, sessions, tools, runners)
Model provider:    OpenRouter (configured as openrouter/openai/gpt-6-luna)
Tool protocol:     MCP (pricing/inventory servers)
Agent protocol:    A2A (HTTP JSON-RPC transport in Module 2)
```

### API Key Setup for This Workshop

```bash
# Set in environment
export OPENROUTER_API_KEY="sk-or-..."

# In Python
import os
os.environ["OPENROUTER_API_KEY"] = "sk-or-..."
```

---

## 11. Our ADK Implementation

Here's how our negotiation simulator uses ADK (detailed in `m2_adk_multiagents/`).

### Buyer Agent — Declarative (Idiomatic ADK)

```python
# m2_adk_multiagents/negotiation_agents/buyer_agent/agent.py

from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool.mcp_toolset import McpToolset, StdioConnectionParams, StdioServerParameters

root_agent = LlmAgent(
    name="buyer_agent",
    model="openrouter/openai/gpt-6-luna",
    description="Real estate buyer agent for 742 Evergreen Terrace, Austin TX.",
    instruction=(
        "You are an expert real estate buyer agent...\n"
        "Maximum budget: $460,000. Call MCP tools before every offer."
    ),
    tools=[
        McpToolset(
            connection_params=StdioConnectionParams(
                server_params=StdioServerParameters(
                    command=sys.executable,
                    args=[_PRICING_SERVER],
                ),
                timeout=30.0,  # MCP startup timeout — the default is too short for Windows cold starts
            )
        )
    ],
    before_tool_callback=_enforce_buyer_allowlist,
)
```

**Key points:**
- No class, no `__aenter__`/`__aexit__`, no manual Runner — just `root_agent = LlmAgent(...)`
- McpToolset goes directly in the `tools` list — ADK manages the lifecycle
- `adk web` discovers this agent automatically from the package structure
- `adk web --a2a` serves it as an A2A endpoint, with its `agent.json` as the Agent Card

### Seller Agent — Dual McpToolsets

```python
# m2_adk_multiagents/negotiation_agents/seller_agent/agent.py

root_agent = LlmAgent(
    name="seller_agent",
    model="openrouter/openai/gpt-6-luna",
    instruction="...",
    tools=[
        McpToolset(...)  # pricing server
        McpToolset(...)  # inventory server — has get_minimum_acceptable_price
    ],
    before_tool_callback=_enforce_seller_allowlist,
)
```

Seller has access to `get_minimum_acceptable_price` — the buyer does not. Same information asymmetry as Module 1, now declarative.

One catch in the `negotiation` orchestrator, where buyer and seller share a session: ADK gives every agent the *other* agents' turns as context, tool results included. So an allowlist alone isn't enough — the buyer could still read the seller's floor-price result. The buyer is created with `include_contents="none"`, so it only sees its current turn (starting at the seller's last reply); what it needs from earlier comes in through `{seller_response}` and `{buyer_offer?}`.

### Negotiation Orchestrator — LoopAgent + SequentialAgent

```python
# m2_adk_multiagents/negotiation_agents/negotiation/agent.py

from google.adk.agents import LlmAgent, LoopAgent, SequentialAgent

buyer = LlmAgent(name="buyer", output_key="buyer_offer", ...)
seller = LlmAgent(name="seller", output_key="seller_response",
                  after_agent_callback=_check_agreement, ...)

round = SequentialAgent(name="round", sub_agents=[buyer, seller])
root_agent = LoopAgent(name="negotiation", sub_agents=[round], max_iterations=5)
```

### How to Run

```bash
# Interactive web UI — pick buyer, seller, or negotiation from dropdown
adk web m2_adk_multiagents/negotiation_agents/

# With A2A endpoints (each agent's Agent Card comes from its agent.json)
adk web --a2a m2_adk_multiagents/negotiation_agents/

# ADK demos (9 concept demos in dropdown)
adk web m2_adk_multiagents/adk_demos/
```

---

## 12. ADK vs Plain Python

Understanding when to use each approach:

```
┌───────────────────────────┬──────────────────┬──────────────────┐
│ Need                      │ Plain Python     │ Google ADK       │
├───────────────────────────┼──────────────────┼──────────────────┤
│ Quick prototype           │ ✅ Best          │ 🔶 Some setup    │
│ Complex state management  │ 🔶 Manual        │ ✅ Session-based │
│ Cyclic workflows          │ 🔶 Manual while  │ ✅ LoopAgent     │
│ MCP tool integration      │ 🔶 Manual client │ ✅ Native        │
│ Multi-agent coordination  │ 🔶 Manual        │ ✅ Sub-agents    │
│ Production deployment     │ ❌ Manual infra  │ ✅ GCP-ready     │
│ Human-in-the-loop         │ ❌ Manual        │ 🔶 Via callbacks │
│ Streaming responses       │ 🔶 Manual        │ ✅ Built-in      │
│ Session persistence       │ ❌ Manual        │ ✅ Session svc   │
└───────────────────────────┴──────────────────┴──────────────────┘
```

### Our Workshop's Approach

This workshop uses **Google ADK** (`m2_adk_multiagents/`) as the production-style implementation:

- ADK `LlmAgent` defines buyer and seller
- `McpToolset` integrates the M1 MCP servers natively
- `Runner` + `InMemorySessionService` manage the per-session conversation state
- ADK workflow agents (`SequentialAgent`, `LoopAgent`) provide bounded multi-agent orchestration
- A2A SDK exposes the seller as an HTTP service so any A2A-compatible client can talk to it

Without a framework, you'd have to build all of this by hand — raw `while True` loops, manual state tracking, custom tool dispatch.

---

## 13. Common Misconceptions

### ❌ "ADK only works with Google Cloud"

**Reality**: ADK runs locally with just a model API key (we use OpenRouter in this workshop via `openrouter/openai/gpt-6-luna`). You don't need GCP for the workshop. Cloud deployment is optional for production.

### ❌ "ADK only works with Gemini"

**Reality**: ADK supports other models via LiteLLM integration (this workshop uses `openrouter/openai/gpt-6-luna`). Gemini has the deepest native integration, but other providers are first-class through the provider-prefixed model id.

### ❌ "McpToolset downloads tools from the internet"

**Reality**: McpToolset connects to MCP servers you specify — either local (stdio) or remote (SSE). It doesn't download or discover tools from any registry automatically.

### ❌ "ADK handles the negotiation logic"

**Reality**: ADK handles infrastructure (sessions, tool calling, streaming). You still define the negotiation strategy in the agent's instruction prompt.

---

# Part II — ADK Internals (Phase 2 Deep-Dive)

The first half of this document showed *what ADK is* and the basic
LlmAgent + Runner + Session + McpToolset + workflow-agent vocabulary.
This half drills into the abstractions you reach for once a single
LlmAgent is no longer enough. Each section has a runnable demo under
[`m2_adk_multiagents/adk_demos/`](../adk_demos/).

---

## 14. Workflow Agents in Depth

ADK ships three workflow agents. They are *not* LlmAgents — they don't
call a model themselves. They orchestrate other agents (which usually
*are* LlmAgents).

> **ADK 2.x note — `Workflow`.** In ADK 2.x, `SequentialAgent`, `ParallelAgent` and `LoopAgent` still work (this workshop uses them, tested on ADK 2.11) but are **deprecated in favor of `Workflow`**, a new graph-based engine (nodes connected by edges, in `google.adk.workflow`). You'll see `DeprecationWarning: SequentialAgent is deprecated in favor of Workflow…` when these agents load. ADK says they will be removed in a future version, and that `Workflow` cannot yet be used as an `LlmAgent` sub-agent. The concepts — run in order, run in parallel, repeat until a condition — carry over.

### 14.1 `SequentialAgent`

Runs `sub_agents` in declaration order. Each child writes into session
state via its `output_key`; subsequent children can read those values
through `{key}` placeholders in their instruction.

```python
SequentialAgent(name="pipeline", sub_agents=[market_brief, drafter, polisher])
```

Use it for: deterministic pipelines (research → draft → polish).

**Demo:** `m2_adk_multiagents/adk_demos/d04_sequential/agent.py`.

### 14.2 `ParallelAgent`

Runs `sub_agents` concurrently. All children share the same session, so
they each write their own `output_key` into state. After all finish,
state contains every key.

```python
ParallelAgent(name="signals", sub_agents=[schools, comps, inventory])
```

Use it for: independent fan-out research where order doesn't matter.

> ⚠️ **State write conflicts.** ParallelAgent does not merge state across
> children automatically; if two children write to the same key the last
> writer wins. Give each child its own `output_key`.

**Demo:** `m2_adk_multiagents/adk_demos/d05_parallel/agent.py`.

### 14.3 `LoopAgent`

Repeats `sub_agents` either until `max_iterations` is hit or until any
event raises `actions.escalate = True`. The escalation signal is the
loop's only natural stopping condition.

```python
LoopAgent(name="haggle_loop", sub_agents=[haggler], max_iterations=5)
```

In the demo, the haggler's `after_agent_callback` parses the proposed
price and sets `callback_context.actions.escalate = True` once the price
is in the target range.

> **Gotcha — a bare escalate in a callback is dropped.** ADK only turns an
> `after_agent_callback` / `before_agent_callback` into an Event when the
> callback returns content **or changes state**. Setting
> `actions.escalate = True` with nothing else produces no event, so the
> `LoopAgent` never sees it and keeps iterating. Always pair it with a
> state write, e.g. `callback_context.state["loop_exit_reason"] = "..."`.
> (Escalating from inside a *tool* via `tool_context.actions` is fine —
> the tool's response event always carries it.)

Use it for: iterate-until-good-enough loops (refine, retry, sample).

**Demo:** `m2_adk_multiagents/adk_demos/d06_loop/agent.py`.

---

## 15. `AgentTool` — Treating an Agent as a Function

`AgentTool(agent=...)` wraps an entire agent and exposes it to *another*
agent as if it were a single function tool. The wrapping agent's
`description` becomes the tool's docstring; its inputs/outputs become the
tool's request/response.

```python
specialist = LlmAgent(name="valuator", description="Estimates fair market value...", ...)
coordinator = LlmAgent(
    name="coordinator",
    instruction="Call the valuator tool when you need a price opinion.",
    tools=[AgentTool(agent=specialist)],
)
```

**Why use AgentTool instead of `sub_agents`?**
- `sub_agents` is for explicit orchestration — the parent decides *when*
  the child runs (via Sequential/Parallel/Loop or explicit transfer).
- `AgentTool` is for *implicit* delegation — the parent's LLM decides
  whether to call the child by reasoning over the tool catalog.

Use AgentTool for "expert hierarchy" patterns where the coordinator may
or may not need a specialist on any given turn.

**Demo:** `m2_adk_multiagents/adk_demos/d07_agent_as_tool/agent.py`.

---

## 16. `ToolContext`, Scoped State, and Artifacts

Any tool function that takes a parameter named `tool_context: ToolContext`
gets ADK's runtime context injected automatically.

```python
def bump_offer_counter(tool_context: ToolContext) -> dict:
    current = tool_context.state.get("user:offer_attempts", 0)
    tool_context.state["user:offer_attempts"] = current + 1
    return {"offer_attempts": current + 1}
```

Through `tool_context` a tool can:

- **Read/write session state**: `tool_context.state[...]`
- **Save/load artifacts** (binary blobs): `await tool_context.save_artifact(...)` / `load_artifact`
- **Influence the run**: `tool_context.actions.escalate = True`,
  `tool_context.actions.transfer_to_agent = "other_agent"`,
  `tool_context.actions.skip_summarization = True`
- **Inspect the call**: `tool_context.function_call_id`, `agent_name`, `invocation_id`

### State scope prefixes

| Prefix     | Lifetime / scope                                              |
|------------|---------------------------------------------------------------|
| (none)     | Bound to the current session.                                 |
| `user:`    | Bound to the `user_id`; survives across sessions.             |
| `app:`     | Bound to the `app_name`; shared across users and sessions.    |
| `temp:`    | Lives only for the current invocation; not persisted.         |

**`user:` vs `app:` in practice:** If Alice and Bob both use the app,
`user:total_offers` has a different value for each (per-buyer). But
`app:total_offers` is global — both see the same counter. `adk web` always
uses `user_id="user"`, so in the UI the two move together; a real app
creates its own `Runner` and passes each person's `user_id`, and then they
diverge.

In our agents, `negotiation_agents/buyer_agent/agent.py` uses
`before_tool_callback=_enforce_buyer_allowlist` to scope the buyer's
allowed tools. The seller has a similar allowlist that additionally
permits `get_minimum_acceptable_price`.

**Demo:** `m2_adk_multiagents/adk_demos/d03_sessions_state/agent.py` —
writes session, `user:`, and `app:` state from one tool.

---

## 17. Callbacks

Callbacks are how you plug *policy* into an agent without changing its
instruction. They run around agent, model, and tool calls (plain functions
or `async` functions both work).

The mental model: **instructions are *suggestive*, callbacks are *deterministic*.**
You can tell the LLM "never offer above $460,000" in its instruction — and most
of the time it'll obey. But under pressure ("the seller is pushing hard"),
GPT-4o will sometimes generate a $470,000 offer anyway. The instruction is a
*nudge*, not a guarantee. A `before_tool_callback` that inspects the price
argument and rejects anything over $460,000 is a *guarantee* — the model
physically cannot bypass it. **When you need a guarantee, use a callback.
When you can tolerate suggestions, use the instruction.**

| Callback                   | Fires when                          | Return value semantics                                  |
|----------------------------|-------------------------------------|---------------------------------------------------------|
| `before_agent_callback`    | before the agent's first model turn | None = continue; `Content` = use this instead of running the agent |
| `after_agent_callback`     | after the agent's last event        | None = continue; `Content` = replace final response     |
| `before_model_callback`    | before each LLM request             | None = continue (mutate `llm_request` in place to edit it); `LlmResponse` = skip the LLM call |
| `after_model_callback`     | after each LLM response             | None = continue; return `LlmResponse` to replace        |
| `before_tool_callback`     | before each tool call               | None = run the tool; `dict` = short-circuit with this result |
| `after_tool_callback`      | after each tool returns             | None = use the tool's result; return value replaces it   |

Each callback receives a `CallbackContext` (or `ToolContext` for tool
callbacks) with the same state/artifact/actions surface as `ToolContext`.

Only `before_agent_callback` and `after_agent_callback` exist on workflow
agents (`LoopAgent`, `SequentialAgent`, `ParallelAgent`) — they never call a
model or tool themselves. The model and tool hooks are `LlmAgent`-only.

In our agents, `negotiation_agents/buyer_agent/agent.py` and
`negotiation_agents/seller_agent/agent.py` use `before_tool_callback`
to enforce a tool allowlist — the buyer can never accidentally call the
seller-private inventory tools, even if the model tries.

**Demo:** `m2_adk_multiagents/adk_demos/d08_callbacks/agent.py` wires five
hooks into one agent, none of whose policies appear in its instruction:
`before_agent` (turn counter), `before_model` (SSN redaction),
`before_tool` (allowlist — the model *does* try the blocked admin tool),
`after_tool` (strips a confidential field from the result), and
`after_model` (removes phone numbers from the reply). Each one also appends
to `state["callback_audit"]`, visible in the `adk web` State tab.

---

## 17.5 The `submit_decision` Pattern — Structured Signals over Free Text

Callbacks let you enforce policy on tool calls. But there's a second pattern
the negotiation orchestrator uses, and it's worth its own section because
*it's the single most important M2 pattern*: **`submit_decision` — a function
tool that the agent calls to record a typed, structured decision in session
state, instead of writing the decision in prose**.

### Why this pattern exists — the `'ACCEPT' in 'acceptable'` bug

Imagine you wanted to detect when the seller agent has accepted an offer.
The naive approach:

```python
# DON'T DO THIS — fragile string parsing
if "ACCEPT" in seller_response_text.upper():
    deal_reached = True
```

This was the naive-baseline lesson playing out at agent scale. The bug: the seller's
MCP tool `get_minimum_acceptable_price` returns text containing
*"minimum **acceptable** price is $445,000"*. The substring check matches
**ACCEPTABLE** and false-triggers acceptance on every counter-offer that
mentions the floor. **We hit this bug in production while building M2.**

The fix is to never read prose. Instead, the seller is *required* to call
a typed function tool with structured arguments:

```python
def submit_decision(
    action: str, price: int, tool_context: ToolContext
) -> dict:
    """Record the seller's structured decision for this round.

    Args:
        action: Exactly "ACCEPT" or "COUNTER" — no other values.
        price:  The price in dollars (e.g., 445000).
    """
    action_upper = action.strip().upper()
    if action_upper not in ("ACCEPT", "COUNTER"):
        return {"error": f"action must be ACCEPT or COUNTER, got: {action}"}
    tool_context.state["seller_decision"] = {
        "action": action_upper,
        "price": price,
    }
    return {"recorded": action_upper, "price": price}
```

The seller's instruction says: *"you MUST call `submit_decision` with
`action='ACCEPT'` or `action='COUNTER'` and the price."* Now the decision
lives in `state['seller_decision']` as a typed dict, not in free-form text.

### Enforcing the rule, not just recording it

Recording the decision in a typed dict fixes *reading* it, but the model
can still *make* the wrong decision. In a live gpt-4o run the seller
countered a $448,480 offer at $463,000 even though its floor was $445,000
and its instruction said it MUST accept anything at or above the floor.

So `submit_decision` also enforces the floor in code. An
`after_tool_callback` copies the floor from the seller's own
`get_minimum_acceptable_price` result into `state["seller_floor_price"]`,
and the tool applies it:

```python
decision = _apply_floor_policy(action_upper, price,
    buyer_offer=tool_context.state.get("buyer_offer_price"),
    floor=tool_context.state.get("seller_floor_price"))
# offer >= floor          -> recorded as ACCEPT at the buyer's price (+ a 'note')
# ACCEPT below the floor  -> error: COUNTER instead
# COUNTER below the floor -> error: use a price at or above your minimum
```

The tool's response tells the model what was recorded, and the instruction
says its reply must follow it. This is the seller-side twin of the buyer's
$460K cap in `submit_offer`.

**Limitation:** the policy only runs when the seller calls `submit_decision`.
The instruction makes that mandatory, but the model can still skip the call
and answer in prose, leaving that turn unchecked. A full fix forces a tool
call until the decision is recorded — ADK's `tool_config` mode `ANY` set per
request from a `before_model_callback`. ADK 2.x's LiteLLM bridge forwards
that to OpenAI as `tool_choice="required"`: the model must call *a* tool
(it doesn't pass `allowed_function_names`, so not necessarily
`submit_decision`), so the callback keeps setting it until the decision is
in state.

### How the loop reads the decision

The `LoopAgent` then escalates based on the typed dict, not on prose:

```python
def _check_agreement(callback_context: CallbackContext):
    """Read structured state, not free text."""
    decision = callback_context.state.get("seller_decision")
    if isinstance(decision, dict) and decision.get("action") == "ACCEPT":
        # State write is required — a bare escalate is dropped (see 14.3).
        callback_context.state["loop_exit_reason"] = f"ACCEPT at ${decision['price']:,}"
        callback_context.actions.escalate = True
    return None
```

`state["seller_decision"]["action"] == "ACCEPT"` is a *dict-field equality
check*. There is no substring matching, no regex, no possible false-positive
from the seller's MCP tool output. The check is **deterministic**.

### The pattern, generalized

This is a recurring production pattern, not specific to negotiation:

1. **Anywhere the agent's *decision* matters more than its *prose***, expose
   a typed function tool whose arguments capture the decision.
2. **Make the agent's instruction tell it to call the tool** — *"You MUST
   call `submit_decision` after every turn."*
3. **Read the decision from `tool_context.state`**, written by the tool —
   not from the agent's text response.

Used in our codebase by:

- `negotiation_agents/negotiation/agent.py` — seller's `submit_decision(action, price)`
  signals ACCEPT vs COUNTER to the `_check_agreement` callback that drives
  `LoopAgent` escalation, and enforces the seller's floor.

This complements (does not replace) the callback pattern. **Callbacks
intercept and enforce. Structured-signal tools capture and record.**
Together they let you build agent loops whose termination logic is
**inspectable, testable, and free of LLM-prose parsing.**

---

## 18. Events, Actions, and Escalation

`Runner.run_async(...)` yields a stream of `Event` objects. Each event
carries:

- `author` — which agent produced it (an LlmAgent name, or workflow agent name).
- `content` — `google.genai.types.Content` with parts (text, function_call,
  function_response).
- `actions` — an `EventActions` with side-effect fields the runner honors:
  `state_delta`, `artifact_delta`, `escalate`, `transfer_to_agent`,
  `skip_summarization`, `requested_auth_configs`.
- `is_final_response()` — convenience predicate: this is the last text
  the agent will emit for the current invocation.

**Demo:** `python m2_adk_multiagents/adk_demos/d09_event_stream/run_event_stream.py`
drives an agent with `InMemoryRunner.run_async()` and prints each of these
fields for every event. Note that the user's message is appended to the
session but is **not** yielded by `run_async()` — only agent-authored
events are.

**Escalation** is how you break out of containers. Setting
`actions.escalate = True` tells the nearest parent workflow agent
(`LoopAgent` is the typical target) to stop iterating after this event.
From an agent callback, the escalate only reaches the loop if the callback
also changes state (otherwise no event is emitted — see 14.3).

State deltas attached to events become the canonical record of how state
changed during the invocation — the `negotiation_agents/negotiation/agent.py`
uses `output_key` and `after_agent_callback` to track round state.

---

## 19. Authentication and Credentials

ADK agents often need credentials to call external services (MCP servers,
APIs, OAuth-protected endpoints). ADK provides a layered auth model.

### Tool-level credential injection

Tools can receive credentials through `ToolContext`. When a tool needs
authentication, it can read from session state or environment:

```python
def call_paid_api(query: str, tool_context: ToolContext) -> dict:
    # Read API key from session state (injected at session creation)
    api_key = tool_context.state.get("app:paid_api_key")
    # Or from environment (simpler, less dynamic)
    api_key = os.environ.get("PAID_API_KEY")
    ...
```

### before_tool_callback for auth enforcement

The `before_tool_callback` pattern used in our buyer/seller agents is
also how you enforce *authorization* — which tools a given agent is
allowed to call, regardless of what the MCP server exposes:

```python
def _enforce_buyer_allowlist(tool, args, tool_context):
    if tool.name not in _BUYER_ALLOWED_TOOLS:
        return {"error": f"tool '{tool.name}' is not authorized"}
    return None
```

### CredentialService (advanced)

ADK ships an `InMemoryCredentialService` (experimental) for managing
OAuth flows. When `adk web` starts, it creates one automatically. For
production, implement a custom `BaseCredentialService` backed by a
secrets manager.

### MCP server credentials

McpToolset with `StdioServerParameters` can pass environment variables
to the spawned server process — this is how you inject API keys:

```python
McpToolset(
    connection_params=StdioConnectionParams(
        server_params=StdioServerParameters(
            command=sys.executable,
            args=["my_server.py"],
            env={"API_KEY": os.environ["API_KEY"]},  # injected
        ),
        timeout=30.0,
    )
)
```

For a **remote** MCP server over Streamable HTTP, credentials travel as HTTP
headers instead — ADK sends them on every MCP request. Demo d02 does this
against `pricing_server.py --http`:

```python
McpToolset(
    connection_params=StreamableHTTPConnectionParams(
        url="http://127.0.0.1:8001/mcp",
        headers={"Authorization": f"Bearer {os.environ['PRICING_MCP_TOKEN']}"},
        timeout=30.0,
    )
)
```

The two kinds of authorization complement each other:

| | Where it runs | Example in the workshop |
|---|---|---|
| **Client-side** (agent decides what it may call) | ADK `before_tool_callback` | buyer/seller allowlists |
| **Server-side** (server decides what this token may do) | MCP server checks the token's scopes | `pricing_server.py --http`: `pricing:read` for the server, `pricing:analyze` for `calculate_discount` |

Server-side checks protect the server from *any* client; client-side checks
keep *your* agent in its lane. A bad token makes ADK load no tools from that
server (401/403); a missing scope comes back as a tool error the model can read.
Over stdio there is no request to authenticate, so only client-side checks apply.

### A2A-level auth

When using `adk web --a2a`, A2A endpoints inherit whatever HTTP auth
the deployment provides. The Agent Card declares supported auth schemes.
For local development, no auth is configured.

---

## 20. Agent Discovery — The `adk web` Convention

`adk web` discovers agents through a specific directory convention.
Understanding this convention is essential for creating new agents.

### The package structure

```
my_agents/                    # ← pass this directory to adk web
    agent_one/                # each subfolder = one agent
        __init__.py           # must contain: from . import agent
        agent.py              # must define: root_agent = LlmAgent(...)
        agent.json            # OPTIONAL: required only for --a2a (Agent Card definition)
    agent_two/
        __init__.py
        agent.py
        agent.json
```

### Discovery rules

1. `adk web my_agents/` scans each immediate subfolder
2. Each subfolder must be a valid Python package (`__init__.py`)
3. The `__init__.py` must import the `agent` module
4. The `agent.py` must define a module-level variable named `root_agent`
5. The `root_agent` can be any ADK agent: `LlmAgent`, `SequentialAgent`, `LoopAgent`, etc.

### What `adk web` creates automatically

For each discovered agent, `adk web` creates:
- A `Runner` instance
- An `InMemorySessionService` (or database-backed via `--session_service_uri`)
- A web UI entry in the dropdown
- Session management and conversation history

### With `--a2a`: additional A2A infrastructure

Adding the `--a2a` flag also creates for each agent **that has an `agent.json` file**:
- An **Agent Card** at `/a2a/<agent_name>/.well-known/agent-card.json`
  (loaded from `agent.json` in the agent folder)
- A **JSON-RPC endpoint** at `POST /a2a/<agent_name>/`
  (handles `message/send` and `message/stream`)
- A **Task store** for managing task lifecycle

**`agent.json` is required for `--a2a`**. Without it, the agent will appear
in the `adk web` chat UI but will NOT get A2A endpoints. The file defines
the Agent Card: name, description, capabilities, skills, URL.

```bash
# Interactive only
adk web m2_adk_multiagents/negotiation_agents/

# Interactive + A2A endpoints
adk web --a2a m2_adk_multiagents/negotiation_agents/
```

### Our workshop structure

```
negotiation_agents/
    buyer_agent/    → root_agent = LlmAgent(name="buyer_agent", ...)
    seller_agent/   → root_agent = LlmAgent(name="seller_agent", ...)
    negotiation/    → root_agent = LoopAgent(name="negotiation", ...)

adk_demos/
    d01_basic_agent/  → root_agent = LlmAgent(name="basic_agent", ...)
    d02_mcp_tools/    → root_agent = LlmAgent(name="mcp_tools_agent", ...)
    ...               → 9 total demo agents
```

**Demo:** `adk web m2_adk_multiagents/adk_demos/` — 9 agents in the dropdown.

---

## 21. ADK ↔ A2A Integration

ADK and A2A are complementary. ADK builds agents; A2A exposes them as
network services. The bridge is `adk web --a2a`.

### How it works

```
agent.py + agent.json             adk web --a2a
─────────────────────             ─────────────────────────
root_agent = LlmAgent(            For each agent folder that has an
    name="seller_agent",            agent.json (others are skipped):
    tools=[McpToolset(...)],        serves agent.json as the Agent Card
)                                   (name, url, capabilities, skills)
                                    and wraps root_agent in a Runner +
                                    A2aAgentExecutor

                                    Serves (under /a2a/seller_agent):
                                      GET /.well-known/agent-card.json
                                      POST / (message/send JSON-RPC)
                                      POST / (message/stream SSE, if the card says streaming: true)
```

(`google.adk.a2a.utils.agent_to_a2a.to_a2a(root_agent)` does the same for a
single agent and *generates* the card from the agent if you don't pass one.)

### The agent as MCP client AND A2A server

A single ADK agent commonly plays both roles:

```
                    ┌──────────────────────────────┐
                    │     seller_agent (ADK)        │
                    │                               │
 A2A client  ──────►  A2A server (auto by adk web) │
 (buyer demo)       │                               │
                    │  LlmAgent                     │
                    │    ├── McpToolset → pricing    │──── MCP client
                    │    └── McpToolset → inventory  │──── MCP client
                    └──────────────────────────────┘
```

- **Inbound**: A2A messages arrive via JSON-RPC
- **Processing**: LlmAgent reasons with GPT-4o, calls MCP tools
- **Outbound**: Response sent back as A2A Task result

### No custom server code needed

Compare with the traditional approach (what we deleted):

| Aspect | Old approach | New approach |
|--------|-------------|-------------|
| Server code | Manual server code | 0 lines (`adk web --a2a`) |
| Agent Card | Manually constructed `AgentCard(...)` | `agent.json` next to `agent.py` |
| Request handling | Custom `AgentExecutor` subclass | Built into ADK |
| Task lifecycle | Manual `TaskUpdater` calls | Automatic |
| MCP lifecycle | `__aenter__`/`__aexit__` context managers | Managed by McpToolset |

### When you need a custom server

`adk web --a2a` covers most cases. You'd write a custom A2A server when:
- You need **push notifications** — ADK's built-in A2A server (`adk web --a2a` and `to_a2a()`) stores push configs but has no push sender, so it never POSTs to a webhook. You'd build the server from the same `Runner` + `A2aAgentExecutor`, plus a2a-sdk's `DefaultRequestHandler` with a `BasePushNotificationSender`
- You need custom HTTP middleware (rate limiting, custom auth)
- You need to transform messages before they reach the agent
- You need to run multiple agents behind a single endpoint with custom routing
- You need to integrate with a non-ADK agent implementation

**Demos:**
- `a2a_demos/a2a_10_wire_lifecycle.py` — client talking to `adk web --a2a`
- `a2a_demos/a2a_11_context_threading.py` — multi-turn via contextId
- `a2a_demos/a2a_12_parts_and_artifacts.py` — multi-part messages
- `a2a_demos/a2a_13_orchestrated_negotiation.py` — buyer polled, seller streamed, chosen from each Agent Card
- `a2a_demos/a2a_14_error_handling.py` — transport, protocol, task and application errors from a client talking to `adk web --a2a`

---

## 22. Putting It All Together

These pieces land in our module as follows:

| Concept                      | Where it lives in the workshop                                  |
|------------------------------|-----------------------------------------------------------------|
| `LlmAgent`                   | `negotiation_agents/buyer_agent/agent.py`, `seller_agent/agent.py` |
| `McpToolset` (multiple)      | Seller connects pricing + inventory McpToolsets                  |
| `before_tool_callback` allowlist | `_enforce_buyer_allowlist`, `_enforce_seller_allowlist`       |
| `SequentialAgent` + `LoopAgent` | `negotiation_agents/negotiation/agent.py`                     |
| `output_key` state passing   | buyer writes `buyer_offer`, seller reads `{buyer_offer}`         |
| `after_agent_callback` escalation | Seller callback checks for ACCEPT, breaks the loop          |
| Workflow agents (Seq/Par/Loop) | `adk_demos/d04–d06`                                            |
| `AgentTool`                  | `adk_demos/d07_agent_as_tool`                                    |
| `ToolContext` scoped state (session / `user:` / `app:`) | `adk_demos/d03_sessions_state` |
| Callbacks (guardrails / allowlist / result filtering) | `adk_demos/d08_callbacks`                 |
| Event stream + state deltas  | `adk_demos/d09_event_stream` (`run_event_stream.py` prints each `Event`) |
| Agent discovery convention   | `__init__.py` + `agent.py` + `root_agent` in every package       |
| ADK ↔ A2A bridge             | `adk web --a2a negotiation_agents/`                              |

Run the demos as a kit: each one shows *one* ADK abstraction in
isolation, then the negotiation agents show them composed.

```bash
# Demos (pick from dropdown)
adk web m2_adk_multiagents/adk_demos/

# Full agents (buyer, seller, negotiation)
adk web m2_adk_multiagents/negotiation_agents/

# A2A endpoints (Agent Cards from each agent.json)
adk web --a2a m2_adk_multiagents/negotiation_agents/
```



| Component | Purpose |
|---|---|
| **LlmAgent** | Define agent with model, instruction, tools |
| **Runner** | Execute agents, manage turn lifecycle |
| **SessionService** | Persist conversation state across turns |
| **FunctionTool** | Wrap Python functions as agent tools |
| **McpToolset** | Connect to MCP servers (stdio or SSE) |
| **AgentTool** | Use one agent as a tool for another |
| **SequentialAgent** | Run sub-agents in order |
| **ParallelAgent** | Run sub-agents concurrently |
| **LoopAgent** | Run sub-agent in a loop |
| **Workshop model id** | openrouter/openai/gpt-6-luna |

---

*← [A2A Protocols](a2a_protocols.md)*
