# Claude Code Automation — Building Production Pipelines with Skills, Prompt Chaining & API Orchestration

> **Comprehensive guide and implementation reference** for automating multi-step content workflows using Claude Code as the development environment and the Anthropic API for execution.

---

## Table of Contents

- [What is Claude Code Automation](#what-is-claude-code-automation)
- [Skill-Based Architecture](#skill-based-architecture)
- [Prompt Chaining Strategies](#prompt-chaining-strategies)
- [Context Window Management](#context-window-management)
- [API Orchestration Patterns](#api-orchestration-patterns)
- [Execution Modes](#execution-modes)
- [Output Processing](#output-processing)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## What is Claude Code Automation

Claude Code provides a powerful development environment for building AI automation pipelines. Instead of running one prompt at a time through a chat interface, Claude Code enables:

- **Scripted execution** — Chain multiple prompts into a single automated workflow
- **Skill loading** — Load structured markdown prompt files as system prompts
- **MCP access** — Direct connections to Canva, Google Drive, Slack, and other tools
- **File I/O** — Read content from files, write outputs to structured directories
- **Error handling** — Catch failures, retry, and log issues automatically

```
Traditional Workflow (Manual)          Claude Code Automation
─────────────────────────────          ───────────────────────

Human opens Claude                     Script triggers pipeline
  ↓                                       ↓
Pastes system prompt                   Loads skill file automatically
  ↓                                       ↓
Types content                          Injects content from file/input
  ↓                                       ↓
Copies output                          Parses output, routes to next step
  ↓                                       ↓
Pastes into next prompt                Chains to next skill automatically
  ↓                                       ↓
Copies final output                    Pushes to Canva/Drive/Slack via MCP
  ↓                                       ↓
Manually uploads to Drive              Generates run log
  ↓                                       ↓
Done (25 minutes)                      Done (3 minutes)
```

---

## Skill-Based Architecture

### What is a Skill?

A skill is a structured markdown file (`.md`) that serves as a reusable, versioned system prompt. Each skill defines:

1. **Role and context** — Who the AI is acting as
2. **Input specification** — What information it needs
3. **Processing instructions** — How to analyze and transform the input
4. **Output format** — Exact structure of the expected output
5. **Quality checks** — Validation criteria for the output

### Skill File Structure

```
┌─────────────────────────────────────────┐
│           SKILL FILE (.md)              │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  HEADER                           │  │
│  │  • Skill name and version         │  │
│  │  • Category and tags              │  │
│  │  • Token estimate                 │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  ROLE DEFINITION                  │  │
│  │  • Expert persona                 │  │
│  │  • Domain expertise               │  │
│  │  • Communication style            │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  INPUT SPECIFICATION              │  │
│  │  • Required fields                │  │
│  │  • Optional parameters            │  │
│  │  • Content format expectations    │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  PROCESSING INSTRUCTIONS          │  │
│  │  • Step-by-step methodology       │  │
│  │  • Decision trees                 │  │
│  │  • Quality criteria               │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  OUTPUT TEMPLATE                  │  │
│  │  • Exact output structure         │  │
│  │  • Section headers                │  │
│  │  • Format specifications          │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### Skill Library Management

| Practice | Description |
|----------|------------|
| **Version Control** | Every skill file includes a version number (e.g., v4.0) |
| **Category Organization** | Skills grouped by function: generation, analysis, production |
| **Dependency Mapping** | Skills declare which other skills they depend on |
| **Token Budgeting** | Each skill includes an estimated token count for planning |
| **A/B Variants** | Multiple versions of a skill for testing different approaches |
| **Changelog** | Documented history of changes to each skill |

---

## Prompt Chaining Strategies

### Strategy 1: Sequential Chain

Each skill runs in order, with the output of one feeding as input to the next.

```
Content ──▶ [Skill A] ──▶ Output A ──▶ [Skill B] ──▶ Output B ──▶ [Skill C] ──▶ Final
```

**Best for:** Linear workflows where each step builds on the previous.

### Strategy 2: Fan-Out Chain

One input feeds into multiple skills that run independently.

```
                    ┌──▶ [Skill A] ──▶ Output A
                    │
Content ────────────┼──▶ [Skill B] ──▶ Output B
                    │
                    └──▶ [Skill C] ──▶ Output C
```

**Best for:** Generating multiple asset types from a single piece of content.

### Strategy 3: Fan-In Chain

Multiple outputs are aggregated into a single downstream skill.

```
Output A ──┐
           │
Output B ──┼──▶ [Aggregator Skill] ──▶ Combined Output
           │
Output C ──┘
```

**Best for:** Creating summary documents or QA reports from multiple outputs.

### Strategy 4: Conditional Chain

Skills are selected dynamically based on content analysis.

```
Content ──▶ [Classifier Skill] ──┬──▶ Type: Post ──▶ [Post Skill]
                                 │
                                 ├──▶ Type: Carousel ──▶ [Carousel Skill]
                                 │
                                 └──▶ Type: Email ──▶ [Email Skill]
```

**Best for:** Pipelines that handle multiple content types automatically.

---

## Context Window Management

When chaining 40+ skills (each 1,000–3,000 words), context window management becomes critical.

### Token Budget Planning

| Component | Typical Size | Strategy |
|-----------|-------------|----------|
| Skill system prompt | 1,000–3,000 tokens | Load fresh per skill call |
| Input content | 500–2,000 tokens | Pass full content to each skill |
| Previous outputs | 500–5,000 tokens | Summarize or pass selectively |
| Response budget | 2,000–4,000 tokens | Reserve for output generation |
| **Total per call** | **4,000–14,000 tokens** | **Well within 200K context** |

### Context Strategies

```
Strategy 1: FRESH CONTEXT (Recommended)
─────────────────────────────────────────
Each skill gets a clean API call with only:
  • Its own system prompt
  • The original content
  • A structured metadata block from previous steps

Total context: 3,000–8,000 tokens per call
Result: Consistent, predictable outputs


Strategy 2: ACCUMULATED CONTEXT
─────────────────────────────────────────
Each skill gets everything from all previous steps:
  • All system prompts
  • All previous outputs
  • The original content

Total context: Grows with each step (10K, 20K, 30K...)
Result: Rich cross-references but higher cost and potential drift


Strategy 3: SUMMARIZED CARRY-FORWARD (Balanced)
─────────────────────────────────────────
Each skill gets:
  • Its own system prompt
  • The original content
  • A 200-word summary of all previous outputs

Total context: 4,000–10,000 tokens per call
Result: Good balance of context and efficiency
```

### Handling Large Skill Files

For skills exceeding 3,000 tokens:

```
Option A: Split into sub-skills
  [Large Skill] ──▶ [Sub-skill 1] + [Sub-skill 2] + [Combiner]

Option B: Compress instructions
  Remove examples, reduce verbosity, keep core logic

Option C: Dynamic loading
  Load only relevant sections based on content type
```

---

## API Orchestration Patterns

### Single Client Run

```
┌────────────────────────────────────┐
│         API CALL SEQUENCE          │
│                                    │
│  Call 1: Visual Architect          │
│  ├── Model: claude-sonnet-4-20250514    │
│  ├── System: [skill-visual.md]     │
│  ├── User: [client content]        │
│  └── Output: image_prompts.md      │
│                                    │
│  Call 2: Carousel Visualiser       │
│  ├── Model: claude-sonnet-4-20250514    │
│  ├── System: [skill-carousel.md]   │
│  ├── User: [client content]        │
│  └── Output: carousel_brief.md     │
│                                    │
│  Call 3: Post Optimizer            │
│  ├── Model: claude-sonnet-4-20250514    │
│  ├── System: [skill-post.md]       │
│  ├── User: [client content]        │
│  └── Output: optimized_post.md     │
│                                    │
│  MCP: Canva Push                   │
│  MCP: Drive Upload                 │
│  Log: Run summary                  │
└────────────────────────────────────┘
```

### Rate Limiting Strategy

| Scenario | Limit | Strategy |
|----------|-------|----------|
| Single client | 3–5 API calls | Sequential, no delay needed |
| Batch (10 clients) | 30–50 calls | 1-second delay between calls |
| Batch (47 clients) | 140–235 calls | Parallel workers with rate limiter |
| Enterprise (100+) | 300+ calls | Queue-based with backpressure |

---

## Execution Modes

### Interactive Mode
Designer runs the pipeline manually via CLI, reviews each step.

### Automated Mode
Pipeline runs end-to-end without human intervention. Designer reviews outputs after completion.

### Scheduled Mode
Pipeline runs on a cron schedule — e.g., every Monday at 9 AM for all clients with approved content.

### Webhook Mode
External trigger (CMS approval, Slack command, API call) starts the pipeline automatically.

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Interactive  │   │  Automated  │   │  Scheduled  │   │   Webhook   │
│             │   │             │   │             │   │             │
│ CLI prompt  │   │ One trigger │   │ Cron job    │   │ HTTP POST   │
│ Step review │   │ Full auto   │   │ Batch run   │   │ CMS trigger │
│ Manual QA   │   │ Log review  │   │ Report      │   │ Slack /cmd  │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
```

---

## Output Processing

### Output Parsing Strategy

```
Raw API Response
       │
       ▼
┌──────────────┐
│ Section      │──▶ Extract named sections from markdown output
│ Parser       │    (## Image Prompts, ## Carousel Slides, etc.)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Format       │──▶ Convert to downstream-compatible format
│ Transformer  │    (Canva JSON, Drive file, Slack message)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Validator    │──▶ Check output completeness and quality
│              │    (required sections present, min length met)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Router       │──▶ Send to correct destination
│              │    (Canva MCP, Drive MCP, local file)
└──────────────┘
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — an AI Agent Developer and Claude Code expert who builds production automation pipelines for agencies and businesses.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`Claude Code Automation` `Claude Code Pipeline` `Prompt Chaining` `AI Skill Architecture` `Anthropic API Orchestration` `Claude API Integration` `Context Window Management` `LLM Pipeline Development` `AI Workflow Automation` `Structured Prompt Engineering` `Multi-Skill Execution` `Content Automation Pipeline` `AI Agent Developer` `Claude Code Expert` `API Rate Limiting` `Batch AI Processing` `Production AI Pipeline`
