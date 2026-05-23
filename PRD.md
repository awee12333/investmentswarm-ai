# InvestmentSwarm — 7 AI Analysts Collaborating on Portfolio Deployment

## Executive Summary

**Tagline:** Multi-Agent Portfolio Management powered by 7 specialized AI agents.

**One-liner:** InvestmentSwarm deploys 7 agents (1 Deterministic + 6 LLM) in a coordinated pipeline for multi-agent portfolio management — consuming 16M tokens/day for continuous autonomous operation.

**Domain:** Multi-Agent Portfolio Management
**Token Target:** 16M tokens/day
**Agents:** 7 (1 Deterministic + 6 LLM)
**Reference:** https://github.com/agno-agi/investment-team

---

## Problem Statement

### The Problem
Current solutions in multi-agent portfolio management are fragmented, single-purpose, and lack the multi-dimensional analysis that autonomous AI agents can provide. No existing system combines deterministic data processing with LLM-powered reasoning in a specialized pipeline for this domain.

### Target Users
- Professional traders and fund managers
- DeFi protocol operators
- Security teams and auditors
- Enterprise compliance departments
- Individual power users seeking automation

### Current Limitations
1. Single-model approaches lack specialization depth
2. No pipeline architecture separating concerns
3. Manual processes can't scale to 24/7 operation
4. Existing tools don't combine deterministic + LLM reasoning
5. No token consumption tracking or budget management

---

## Architecture Design

```
┌─────────────────────────────────────────────────────────────────┐
│                    InvestmentSwarm Pipeline                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [External Data Sources]                                        │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────────────────────────────┐                      │
│  │  DETERMINISTIC LAYER (1 agents)          │                      │
│  │  Market Regime Detector  │
│  └──────────────────┬───────────────────┘                      │
│                     │                                           │
│                     ▼                                           │
│  ┌──────────────────────────────────────┐                      │
│  │  LLM ANALYSIS LAYER (6 agents)           │                      │
│  │  Equity Analyst → Macro Strategist → Quant Modeler  │
│  │  ESG/Narrative Analyst → Risk Allocator → Consensus Builder  │
│  └──────────────────────────────────────┘                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Agent Specifications

### Agent 1: Market Regime Detector (Deterministic)

**Purpose:** Classify market regime from volatility, correlation, and momentum signals

**Input Model:**
```python
class Agent1Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent1Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** 0 (deterministic)

### Agent 2: Equity Analyst (LLM)

**Purpose:** Deep fundamental analysis of individual stocks and crypto assets

**Input Model:**
```python
class Agent2Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent2Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~1,777 tokens/call

### Agent 3: Macro Strategist (LLM)

**Purpose:** Global macro analysis — rates, currencies, commodities, geopolitics

**Input Model:**
```python
class Agent3Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent3Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~1,777 tokens/call

### Agent 4: Quant Modeler (LLM)

**Purpose:** Statistical factor models, mean-variance optimization

**Input Model:**
```python
class Agent4Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent4Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~1,777 tokens/call

### Agent 5: ESG/Narrative Analyst (LLM)

**Purpose:** ESG scoring and narrative/theme identification

**Input Model:**
```python
class Agent5Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent5Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~1,777 tokens/call

### Agent 6: Risk Allocator (LLM)

**Purpose:** Portfolio construction with risk parity and drawdown constraints

**Input Model:**
```python
class Agent6Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent6Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~1,777 tokens/call

### Agent 7: Consensus Builder (LLM)

**Purpose:** Synthesize all analyst views into final allocation decision

**Input Model:**
```python
class Agent7Input(BaseModel):
    # Domain-specific input fields
    data: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent7Output(BaseModel):
    # Domain-specific output fields
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~1,777 tokens/call


---

## Token Consumption Plan

### Per-Agent Breakdown

| Agent | Type | Calls/Day | Tokens/Call | Daily Tokens |
|-------|------|-----------|-------------|--------------|
| Agent 1: Market Regime Detector | Deterministic | 50,000 | 0 | 0 |
| Agent 2: Equity Analyst | LLM | 1,333 | 2,000 | 2,666,666 |
| Agent 3: Macro Strategist | LLM | 1,333 | 2,000 | 2,666,666 |
| Agent 4: Quant Modeler | LLM | 1,333 | 2,000 | 2,666,666 |
| Agent 5: ESG/Narrative Analyst | LLM | 1,333 | 2,000 | 2,666,666 |
| Agent 6: Risk Allocator | LLM | 1,333 | 2,000 | 2,666,666 |
| Agent 7: Consensus Builder | LLM | 1,333 | 2,000 | 2,666,666 |
| **TOTAL** | | | | **~16M** |

### Projections

| Period | Tokens | Notes |
|--------|--------|-------|
| Daily | 16M | Full operation |
| Weekly | 112M | 24/7 continuous |
| Monthly | 480M | All conditions |
| Yearly | 5.8B | Full scale |

---

## Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Language | Python 3.11+ | Core runtime |
| CLI | Click + Rich | Terminal interface |
| API | FastAPI + WebSocket | REST + streaming |
| Database | SQLite | Token tracking |
| LLM Client | OpenAI SDK (MiMo) | Agent reasoning |
| Blockchain | web3.py / solana-py | On-chain ops |
| Testing | pytest | Test suite |
| Monitoring | Prometheus | Metrics |

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Deterministic agents implementation
- [ ] Data pipeline and ingestion
- [ ] Database schema and CLI skeleton

### Phase 2: LLM Integration (Week 3-4)
- [ ] LLM agent implementations with MiMo
- [ ] Prompt engineering and optimization
- [ ] Token tracking per agent

### Phase 3: Pipeline Integration (Week 5-6)
- [ ] End-to-end pipeline orchestration
- [ ] Error handling and retry logic
- [ ] Integration and performance tests

### Phase 4: Production (Week 7-8)
- [ ] Dashboard and monitoring
- [ ] Performance optimization
- [ ] Demo video and grant submission

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Pipeline Throughput | >1000 items/day | Processing capacity |
| Agent Accuracy | >85% | Per-agent evaluation |
| Token Consumption | 16M/day | SQLite tracking |
| Latency | <5 seconds | End-to-end |
| Uptime | 99.5% | Monitoring |

---

## Grant Narrative

### Why InvestmentSwarm Deserves MiMo Tokens

**Real Problem:** Multi-Agent Portfolio Management requires continuous, multi-dimensional analysis that humans cannot perform 24/7. Multi-agent AI is the only scalable solution.

**Genuine Multi-Agent:** 7 agents each handle a distinct aspect of the pipeline. Deterministic agents provide speed and reliability. LLM agents provide reasoning and adaptability. This is true agent collaboration, not a wrapper.

**Token Consumption is Real:** 16M tokens/day reflects the depth of analysis required. Each LLM agent processes rich domain context requiring substantial token budgets for quality reasoning.

**MiMo is Essential:** Each agent requires different reasoning capabilities — from pattern recognition to risk assessment to decision synthesis. MiMo's versatility powers all of them.

---

*Built for MiMo 100T Token Grant — Multi-Agent Portfolio Management with Multi-Agent AI*
