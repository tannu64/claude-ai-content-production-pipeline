# Prompt Chaining Pipeline — Multi-Skill LLM Execution Engine for Content Production

> **Advanced prompt chaining engine** that orchestrates multiple Claude AI skills in sequence, managing context, outputs, and dependencies to automate complex content production workflows.

---

## Table of Contents

- [What is Prompt Chaining](#what-is-prompt-chaining)
- [Chain Architecture](#chain-architecture)
- [Execution Engine Design](#execution-engine-design)
- [Context Management Strategies](#context-management-strategies)
- [Output Routing](#output-routing)
- [Chain Patterns](#chain-patterns)
- [Token Optimization](#token-optimization)
- [Quality Assurance in Chains](#quality-assurance-in-chains)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## What is Prompt Chaining

Prompt chaining is the technique of linking multiple AI prompt executions where the output of one prompt becomes the input (or context) for the next. In content production:

```
MANUAL PROCESS (Before)                    PROMPT CHAIN (After)
───────────────────────                    ─────────────────────

Open Claude                               Single trigger
  ↓                                           ↓
Paste Visual Architect skill               Chain loads Skill 1 (Visual Architect)
  ↓                                           ↓
Paste content                              API call with skill + content
  ↓                                           ↓
Wait for output                            Output 1 → saved to file
  ↓                                           ↓
Copy output to file                        Chain loads Skill 2 (Carousel Builder)
  ↓                                           ↓
Open Claude again                          API call with skill + content + metadata
  ↓                                           ↓
Paste Carousel skill                       Output 2 → routed to Canva MCP
  ↓                                           ↓
Paste same content                         Chain loads Skill 3 (Post Optimizer)
  ↓                                           ↓
Wait for output                            API call with skill + content + metadata
  ↓                                           ↓
Copy to Canva manually                     Output 3 → routed to Drive MCP
  ↓                                           ↓
Repeat for more skills...                  All done. Log generated.

Time: 25-40 minutes                        Time: 3-5 minutes
Steps: 12-20 manual                        Steps: 1 (trigger)
```

---

## Chain Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    PROMPT CHAINING ENGINE                         │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    CHAIN DEFINITION                       │   │
│  │                                                          │   │
│  │  Step 1: Visual Architect ──────────────▶ Output: File   │   │
│  │    │                                                     │   │
│  │    ▼                                                     │   │
│  │  Step 2: Carousel Visualiser ──────────▶ Output: Canva   │   │
│  │    │                                                     │   │
│  │    ▼                                                     │   │
│  │  Step 3: Post Optimizer ───────────────▶ Output: File    │   │
│  │    │                                                     │   │
│  │    ▼                                                     │   │
│  │  Step 4: QA Validator ─────────────────▶ Output: Report  │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    EXECUTION ENGINE                       │   │
│  │                                                          │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐   │   │
│  │  │ Skill       │ │ API         │ │ Output          │   │   │
│  │  │ Loader      │ │ Caller      │ │ Parser          │   │   │
│  │  │             │ │             │ │                 │   │   │
│  │  │ Read .md    │ │ Call Claude │ │ Extract sections│   │   │
│  │  │ Inject vars │ │ Handle rate │ │ Format output   │   │   │
│  │  │ Build prompt│ │ Parse resp  │ │ Route to dest   │   │   │
│  │  └─────────────┘ └─────────────┘ └─────────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    CONTEXT MANAGER                        │   │
│  │                                                          │   │
│  │  • Track token usage across chain                        │   │
│  │  • Select context strategy per step                      │   │
│  │  • Summarize previous outputs when needed                │   │
│  │  • Pass metadata between steps                           │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

---

## Execution Engine Design

### Step Execution Flow

```
For each step in chain:

  ┌────────────────────┐
  │ 1. Load Skill File │
  │    (.md → prompt)  │
  └─────────┬──────────┘
            ▼
  ┌────────────────────┐
  │ 2. Build Context   │
  │    System: skill   │
  │    User: content   │
  │    Meta: previous  │
  └─────────┬──────────┘
            ▼
  ┌────────────────────┐
  │ 3. Check Token     │
  │    Budget          │
  │    (within limit?) │
  └─────────┬──────────┘
            ▼
  ┌────────────────────┐
  │ 4. API Call        │
  │    Claude Sonnet   │
  │    (w/ retry)      │
  └─────────┬──────────┘
            ▼
  ┌────────────────────┐
  │ 5. Parse Output    │
  │    Extract sections│
  │    Validate format │
  └─────────┬──────────┘
            ▼
  ┌────────────────────┐
  │ 6. Route Output    │
  │    → File / MCP    │
  │    → Next step ctx │
  └─────────┬──────────┘
            ▼
  ┌────────────────────┐
  │ 7. Log Step        │
  │    Status, tokens, │
  │    output path     │
  └────────────────────┘
```

### Chain Configuration

| Parameter | Description | Default |
|-----------|------------|---------|
| `chain_name` | Human-readable chain identifier | Required |
| `steps` | Ordered list of skill executions | Required |
| `context_strategy` | How to pass context between steps | "fresh" |
| `error_policy` | Skip / abort / retry on failure | "skip_and_log" |
| `output_directory` | Where to save output files | ./output/{client}/{date} |
| `mcp_targets` | Which MCPs to push results to | [] |
| `log_level` | Verbosity of execution logs | "info" |

---

## Context Management Strategies

### Strategy Comparison

```
┌────────────────────────────────────────────────────────────────┐
│              CONTEXT STRATEGY COMPARISON                        │
│                                                                │
│  FRESH CONTEXT (Recommended for most chains)                   │
│  ─────────────────────────────────────────                     │
│  Each step gets: Skill prompt + Original content + Metadata    │
│  Tokens per step: ~3K-8K                                       │
│  Pros: Consistent, predictable, no context pollution           │
│  Cons: Steps can't reference previous step details             │
│                                                                │
│  ──────────────────────────────────────────                    │
│                                                                │
│  CARRY-FORWARD CONTEXT (For dependent chains)                  │
│  ──────────────────────────────────────────                    │
│  Each step gets: Skill + Content + Previous output summary     │
│  Tokens per step: ~5K-12K                                      │
│  Pros: Steps can build on previous outputs                     │
│  Cons: Slightly higher token usage, potential drift            │
│                                                                │
│  ──────────────────────────────────────────                    │
│                                                                │
│  FULL ACCUMULATION (For complex analysis chains)               │
│  ──────────────────────────────────────────                    │
│  Each step gets: Everything from all previous steps            │
│  Tokens per step: Grows (10K, 20K, 40K...)                    │
│  Pros: Maximum context awareness                               │
│  Cons: Expensive, risk of context confusion                    │
└────────────────────────────────────────────────────────────────┘
```

### Metadata Block (Passed Between Steps)

```
{
  "chain_id": "run-2026-04-10-14-30",
  "client": "Acme Corp",
  "content_type": "linkedin_post",
  "step_number": 3,
  "total_steps": 5,
  "previous_outputs": {
    "visual_architect": {
      "status": "success",
      "output_path": "output/acme/image-prompts.md",
      "sections": ["hero_image", "supporting_visuals"],
      "summary": "Generated 3 image prompts: hero leadership shot, team collaboration, data visualization"
    },
    "carousel_visualiser": {
      "status": "success",
      "output_path": "output/acme/carousel-brief.md",
      "sections": ["slides", "layout_direction", "qa_notes"],
      "summary": "10-slide carousel on leadership tips, modern minimal layout"
    }
  }
}
```

---

## Output Routing

```
Step Output
     │
     ▼
┌──────────────┐
│ Output Router │
└──────┬───────┘
       │
       ├── destination: "file"
       │   └──▶ Write to output/{client}/{date}/{filename}.md
       │
       ├── destination: "canva_mcp"
       │   └──▶ Push to Canva via MCP → Return design URL
       │
       ├── destination: "drive_mcp"
       │   └──▶ Upload to Google Drive client folder
       │
       ├── destination: "slack_mcp"
       │   └──▶ Post notification to team channel
       │
       ├── destination: "next_step"
       │   └──▶ Pass as context to the next chain step
       │
       └── destination: "log"
           └──▶ Append to execution log
```

---

## Chain Patterns

### Pattern 1: Content Production Chain

```
Content ──▶ [Visual Architect] ──▶ Image Prompts (file)
        ──▶ [Carousel Builder] ──▶ Carousel Brief (Canva MCP)
        ──▶ [Post Optimizer]   ──▶ Optimized Copy (file)
        ──▶ [QA Validator]     ──▶ Quality Report (file)
```

### Pattern 2: Strategy-to-Production Chain

```
Brief ──▶ [Content Strategist] ──▶ Content Plan
     ──▶ [Copywriter]          ──▶ Draft Copy
     ──▶ [Editor]              ──▶ Polished Copy
     ──▶ [Visual Architect]    ──▶ Image Prompts
     ──▶ [Carousel Builder]    ──▶ Canva Design
```

### Pattern 3: Multi-Platform Chain

```
Content ──▶ [LinkedIn Optimizer]  ──▶ LinkedIn Post
        ──▶ [Twitter Optimizer]   ──▶ Twitter Thread
        ──▶ [Email Adapter]       ──▶ Newsletter Block
        ──▶ [Blog Expander]       ──▶ Blog Draft
```

### Pattern 4: Analysis Chain

```
Content ──▶ [Audience Analyzer]    ──▶ Audience Report
        ──▶ [Competitor Scanner]   ──▶ Competitor Brief
        ──▶ [SEO Analyzer]        ──▶ Keyword Report
        ──▶ [Strategy Generator]  ──▶ Recommendations
```

---

## Token Optimization

| Technique | Savings | When to Use |
|-----------|---------|-------------|
| **Fresh context per step** | 50–80% vs accumulation | Default for all chains |
| **Skill compression** | 20–30% per skill | Skills over 3,000 tokens |
| **Output summarization** | 60–70% carry-forward | When steps need previous context |
| **Section extraction** | 40–50% per pass | When only specific sections matter |
| **Parallel execution** | N/A (time savings) | Independent steps in fan-out chains |

---

## Quality Assurance in Chains

### QA Validator Step

Add a QA step at the end of any chain to verify output quality:

```
QA Validator checks:
  ✓ All expected sections present in each output
  ✓ Minimum content length met per section
  ✓ Client name correctly referenced
  ✓ Brand voice consistency
  ✓ No placeholder text remaining
  ✓ Carousel slide count matches brief
  ✓ Image prompt format compatible with generation tool
  ✓ CTA present in final outputs
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — an AI Agent Developer specializing in prompt chaining architectures and multi-skill execution engines for content production.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`Prompt Chaining Pipeline` `LLM Skill Chaining` `Multi-Prompt Orchestration` `AI Content Pipeline` `Claude API Prompt Chain` `Context Window Management` `Token Optimization LLM` `Sequential AI Execution` `AI Workflow Engine` `Prompt Engineering Pipeline` `Multi-Step AI Automation` `Content Production Chain` `AI Agent Developer` `LLM Pipeline Architecture` `Claude Code Expert`
