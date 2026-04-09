# AI Content Pipeline Architecture — System Design for Automated Multi-Skill Content Production

> **Complete architecture reference** for building scalable AI content production pipelines using Claude Code, MCP integrations, and intelligent prompt chaining.

---

## Table of Contents

- [High-Level Architecture](#high-level-architecture)
- [Component Design](#component-design)
- [Data Flow Architecture](#data-flow-architecture)
- [Skill Registry Design](#skill-registry-design)
- [MCP Integration Architecture](#mcp-integration-architecture)
- [Error Handling Architecture](#error-handling-architecture)
- [Scaling Architecture](#scaling-architecture)
- [Security Architecture](#security-architecture)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CONTENT PRODUCTION SYSTEM                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                       PRESENTATION LAYER                        │    │
│  │                                                                 │    │
│  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   │    │
│  │   │  CLI Client   │   │  Web Client  │   │  API Endpoint    │   │    │
│  │   │  (Designer)   │   │  (Optional)  │   │  (Webhooks)      │   │    │
│  │   └──────┬───────┘   └──────┬───────┘   └────────┬─────────┘   │    │
│  └──────────┼──────────────────┼────────────────────┼──────────────┘    │
│             │                  │                    │                    │
│             ▼                  ▼                    ▼                    │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      ORCHESTRATION LAYER                        │    │
│  │                                                                 │    │
│  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   │    │
│  │   │  Pipeline     │   │  Job Queue   │   │  Context         │   │    │
│  │   │  Controller   │   │  Manager     │   │  Manager         │   │    │
│  │   └──────┬───────┘   └──────┬───────┘   └────────┬─────────┘   │    │
│  └──────────┼──────────────────┼────────────────────┼──────────────┘    │
│             │                  │                    │                    │
│             ▼                  ▼                    ▼                    │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                       EXECUTION LAYER                           │    │
│  │                                                                 │    │
│  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   │    │
│  │   │  Skill        │   │  Prompt      │   │  Output          │   │    │
│  │   │  Runner       │   │  Chainer     │   │  Formatter       │   │    │
│  │   └──────┬───────┘   └──────┬───────┘   └────────┬─────────┘   │    │
│  └──────────┼──────────────────┼────────────────────┼──────────────┘    │
│             │                  │                    │                    │
│             ▼                  ▼                    ▼                    │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      INTEGRATION LAYER                          │    │
│  │                                                                 │    │
│  │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌──────────────┐    │    │
│  │   │ Claude  │  │ Canva   │  │ Google  │  │ Slack/Email  │    │    │
│  │   │ API     │  │ MCP     │  │ Drive   │  │ MCP          │    │    │
│  │   └─────────┘  └─────────┘  └─────────┘  └──────────────┘    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                        DATA LAYER                               │    │
│  │                                                                 │    │
│  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   │    │
│  │   │  Skill Files  │   │  Run Logs    │   │  Client Config   │   │    │
│  │   │  (.md)        │   │  (.json)     │   │  (.yaml)         │   │    │
│  │   └──────────────┘   └──────────────┘   └──────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Component Design

### Pipeline Controller

The central orchestrator that manages the entire content production workflow.

```
Pipeline Controller
├── Input Validator
│   ├── Client name resolution
│   ├── Content format detection (text, file path, URL)
│   └── Asset type classification
├── Execution Planner
│   ├── Skill sequence builder
│   ├── Dependency graph resolver
│   └── Resource allocator
├── State Manager
│   ├── Pipeline state tracking
│   ├── Checkpoint creation
│   └── Resume-from-failure support
└── Output Coordinator
    ├── Result aggregation
    ├── MCP dispatch routing
    └── Log generation
```

### Skill Runner

Responsible for loading and executing structured markdown skill files against the Claude API.

```
Skill Runner
├── Skill Loader
│   ├── File parser (.md → structured prompt)
│   ├── Variable injector (client name, content, date)
│   └── Version validator (skill version compatibility)
├── API Caller
│   ├── System prompt assembly
│   ├── Token budget calculator
│   ├── Rate limit handler
│   └── Response parser
└── Output Processor
    ├── Format validator
    ├── Section extractor
    └── Downstream input formatter
```

### Context Manager

Handles context window optimization when chaining multiple large skills.

```
Context Manager
├── Token Counter
│   ├── System prompt sizing
│   ├── Content sizing
│   └── Available response budget
├── Context Strategy Selector
│   ├── Full context (skills < 4K tokens total)
│   ├── Summarized carry-forward (skills 4K–16K)
│   └── Independent execution with shared metadata (skills > 16K)
└── Memory Handler
    ├── Cross-skill variable passing
    ├── Client metadata persistence
    └── Run context accumulation
```

---

## Data Flow Architecture

```
┌──────────┐     ┌──────────────┐     ┌─────────────────┐
│  INPUT   │────▶│  VALIDATION  │────▶│  SKILL QUEUE    │
│          │     │              │     │                 │
│ Client:  │     │ • Name match │     │ 1. Visual Arch  │
│ "Acme"   │     │ • Content OK │     │ 2. Carousel Viz │
│          │     │ • Type check │     │ 3. Post Opt     │
│ Content: │     │              │     │ 4. Brief Gen    │
│ [text]   │     └──────────────┘     └────────┬────────┘
└──────────┘                                    │
                                                ▼
                                    ┌─────────────────────┐
                                    │  SEQUENTIAL RUNNER   │
                                    │                     │
                                    │  Skill 1 ──▶ Output │──┐
                                    │  Skill 2 ──▶ Output │──┤
                                    │  Skill 3 ──▶ Output │──┤
                                    │  Skill 4 ──▶ Output │──┤
                                    └─────────────────────┘  │
                                                              │
                              ┌────────────────────────────────┘
                              ▼
                   ┌──────────────────────┐
                   │    OUTPUT ROUTER     │
                   │                      │
                   │  ┌────────────────┐  │
                   │  │ Canva MCP      │──│──▶ Design file created
                   │  └────────────────┘  │
                   │  ┌────────────────┐  │
                   │  │ Drive MCP      │──│──▶ Files uploaded to folder
                   │  └────────────────┘  │
                   │  ┌────────────────┐  │
                   │  │ Slack MCP      │──│──▶ Notification sent
                   │  └────────────────┘  │
                   │  ┌────────────────┐  │
                   │  │ Log Writer     │──│──▶ Run log saved
                   │  └────────────────┘  │
                   └──────────────────────┘
```

---

## Skill Registry Design

Skills are structured markdown prompt files stored in a flat or categorized directory structure.

### Skill File Format

```
skills/
├── content-generation/
│   ├── visual-architect-v4.0.md
│   ├── carousel-visualiser-v2.1.md
│   ├── post-optimizer-v3.2.md
│   └── email-sequencer-v1.5.md
├── production-briefs/
│   ├── design-brief-generator-v2.0.md
│   ├── video-brief-generator-v1.3.md
│   └── photography-brief-v1.0.md
├── strategy/
│   ├── content-calendar-builder-v2.0.md
│   ├── audience-analyzer-v1.8.md
│   └── competitor-mapper-v1.2.md
└── registry.yaml
```

### Skill Metadata Schema

| Field | Type | Purpose |
|-------|------|---------|
| `name` | string | Human-readable skill name |
| `version` | semver | Version tracking |
| `category` | string | Skill classification |
| `input_type` | enum | text, file, structured |
| `output_format` | enum | markdown, json, structured |
| `token_estimate` | integer | Approximate system prompt token count |
| `dependencies` | list | Skills that must run before this one |
| `output_sections` | list | Named sections in the output for parsing |

### Dependency Graph Example

```
                    ┌──────────────────┐
                    │ Content Strategy │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │ Post Optimizer   │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
   ┌──────────────┐ ┌───────────────┐ ┌──────────────┐
   │Visual Archit.│ │Carousel Viz.  │ │Email Sequence│
   └──────────────┘ └───────────────┘ └──────────────┘
              │              │              │
              ▼              ▼              ▼
   ┌──────────────┐ ┌───────────────┐ ┌──────────────┐
   │ Manus Prompts│ │ Canva Push    │ │ SMTP Send    │
   └──────────────┘ └───────────────┘ └──────────────┘
```

---

## MCP Integration Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  MCP INTEGRATION HUB                     │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │              MCP Connection Manager               │  │
│  │                                                   │  │
│  │  • Connection pooling                             │  │
│  │  • Auth token refresh                             │  │
│  │  • Health check monitoring                        │  │
│  │  • Retry with exponential backoff                 │  │
│  └───────────────┬───────────────────────────────────┘  │
│                  │                                       │
│    ┌─────────────┼─────────────┬─────────────┐          │
│    ▼             ▼             ▼             ▼          │
│  ┌──────┐   ┌────────┐   ┌────────┐   ┌─────────┐     │
│  │Canva │   │G.Drive │   │ Slack  │   │ Notion  │     │
│  │      │   │        │   │        │   │         │     │
│  │Create│   │Upload  │   │Send    │   │Update   │     │
│  │Design│   │Files   │   │Alert   │   │Database │     │
│  │      │   │Create  │   │Post    │   │Create   │     │
│  │Export│   │Folder  │   │Channel │   │Page     │     │
│  └──────┘   └────────┘   └────────┘   └─────────┘     │
└─────────────────────────────────────────────────────────┘
```

---

## Error Handling Architecture

| Error Type | Detection | Response | Recovery |
|-----------|-----------|----------|----------|
| **API Rate Limit** | 429 response code | Exponential backoff | Auto-retry after delay |
| **MCP Connection Failure** | Timeout / connection refused | Log error, skip step | Flag for manual intervention |
| **Skill Parse Error** | Malformed output | Re-run with simplified prompt | Fall back to raw output |
| **Client Folder Missing** | Drive 404 | Auto-create folder | Continue pipeline |
| **Token Limit Exceeded** | Token count > model max | Truncate content, summarize | Use chunked execution |
| **Auth Token Expired** | 401 response | Refresh token flow | Retry with new token |
| **Canva Template Missing** | Template not found | Log warning | Create from blank template |

### Error Recovery Flow

```
Pipeline Step Fails
        │
        ▼
  ┌─────────────┐     YES     ┌─────────────┐
  │ Retryable?  │────────────▶│ Retry (3x)  │
  └──────┬──────┘             └──────┬──────┘
         │ NO                        │
         ▼                    ┌──────▼──────┐     YES
  ┌─────────────┐             │  Succeeded? │────────▶ Continue
  │ Skip & Log  │             └──────┬──────┘
  └──────┬──────┘                    │ NO
         │                           ▼
         │                    ┌─────────────┐
         └───────────────────▶│ Skip & Log  │
                              └──────┬──────┘
                                     │
                                     ▼
                              ┌─────────────┐
                              │ Continue     │
                              │ Pipeline     │
                              └─────────────┘
```

---

## Scaling Architecture

```
                    SINGLE CLIENT MODE
                    ──────────────────
                    Input ──▶ Pipeline ──▶ Output
                    (1 run, sequential)


                    BATCH MODE (v2)
                    ────────────────
                    ┌──────────────────────┐
                    │     Job Queue        │
                    │                      │
                    │  Client A ──┐        │
                    │  Client B ──┤        │
                    │  Client C ──┤        │
                    │  Client D ──┘        │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │   Worker Pool (n=3)  │
                    │                      │
                    │  Worker 1: Client A  │
                    │  Worker 2: Client B  │
                    │  Worker 3: Client C  │
                    │  (Client D queued)   │
                    └──────────────────────┘


                    ENTERPRISE MODE (v3)
                    ────────────────────
                    ┌──────────────────────┐
                    │   Load Balancer      │
                    └──────────┬───────────┘
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
                 Server 1   Server 2   Server 3
                 (15 clients)(15 clients)(17 clients)
```

---

## Security Architecture

| Layer | Measure | Implementation |
|-------|---------|----------------|
| **API Keys** | Environment variables | Never stored in code or config files |
| **MCP Auth** | OAuth 2.0 tokens | Stored in encrypted credential store |
| **Client Data** | Isolated per client | Separate Drive folders, no cross-access |
| **Logs** | Sanitized output | No client content in logs, only metadata |
| **Access Control** | Role-based permissions | Admin vs. Designer access levels |
| **Audit Trail** | Immutable run logs | Every action timestamped and logged |

---

## 👋 Hire Me

I'm **Tanveer Hussain** — an AI Agent Developer specializing in production-grade content automation pipelines using Claude Code, Anthropic API, and MCP integrations.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`AI Pipeline Architecture` `Claude Code System Design` `MCP Integration Architecture` `Content Automation Architecture` `Prompt Chaining Design` `Skill Registry Pattern` `Multi-Agent Architecture` `AI Workflow Design` `Production Pipeline Design` `Claude API Architecture` `Canva MCP Architecture` `Google Drive MCP Design` `Batch Processing Architecture` `AI Agent Developer` `LLM Pipeline Design` `Error Recovery Architecture` `Scaling AI Pipelines` `Enterprise Content Automation`
