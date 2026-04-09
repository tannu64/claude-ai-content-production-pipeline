# CLI Production Interface — Designer-Friendly Command Line Tool for AI Content Pipelines

> **Simple, intuitive CLI tool** that enables non-technical designers and content managers to trigger AI content pipelines, monitor progress, and manage outputs — no coding required.

---

## Table of Contents

- [Overview](#overview)
- [Interface Design Philosophy](#interface-design-philosophy)
- [Command Reference](#command-reference)
- [Interactive Mode](#interactive-mode)
- [Output Display](#output-display)
- [Configuration](#configuration)
- [Accessibility for Non-Technical Users](#accessibility-for-non-technical-users)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Overview

The CLI production interface bridges the gap between complex AI automation pipelines and the designers who need to use them daily. The design principle: **if a designer can use Canva, they can use this tool.**

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   $ content-pipeline run                                    │
│                                                             │
│   📋 Client name: Acme Corp                                │
│   📄 Content source: paste                                  │
│                                                             │
│   Paste your approved content below (press Enter twice      │
│   when done):                                               │
│                                                             │
│   > Leadership isn't about having all the answers...        │
│   > [content continues]                                     │
│   >                                                         │
│                                                             │
│   ✓ Client: Acme Corp                                      │
│   ✓ Content: 342 words detected                            │
│   ✓ Pipeline: Standard (Visual + Carousel + Post)          │
│                                                             │
│   Running pipeline...                                       │
│                                                             │
│   [1/4] Visual Architect ████████████████████ Done (28s)    │
│   [2/4] Carousel Builder ████████████████████ Done (35s)    │
│   [3/4] Canva Push       ████████████████████ Done (8s)     │
│   [4/4] Drive Upload     ████████████████████ Done (5s)     │
│                                                             │
│   ✓ Pipeline complete!                                      │
│                                                             │
│   📁 Drive: /Clients/Acme Corp/2026-04/                    │
│   🎨 Canva: https://canva.com/design/xxxxx                 │
│   📊 Log:   ./logs/run-2026-04-10-14-30.json               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Interface Design Philosophy

### Principles

| Principle | Implementation |
|-----------|---------------|
| **Minimal input** | Only ask what's absolutely needed (client + content) |
| **Clear progress** | Visual progress bars with step names |
| **Plain language** | No technical jargon in prompts or output |
| **Safe defaults** | Standard pipeline runs without configuration |
| **Error clarity** | Human-readable error messages with suggested fixes |
| **Quick reference** | Built-in help that explains everything |

### Who Uses This Tool

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Designer   │     │  Content    │     │  Account    │
│             │     │  Manager    │     │  Manager    │
│ Daily user  │     │ Weekly user │     │ Occasional  │
│ Runs single │     │ Runs batch  │     │ Checks logs │
│ pipelines   │     │ runs        │     │ and reports │
└─────────────┘     └─────────────┘     └─────────────┘
```

---

## Command Reference

### Core Commands

| Command | Description | Example |
|---------|------------|---------|
| `run` | Run pipeline for one client | `content-pipeline run` |
| `batch` | Run pipeline for multiple clients | `content-pipeline batch` |
| `status` | Check status of running pipeline | `content-pipeline status` |
| `log` | View recent run logs | `content-pipeline log` |
| `clients` | List all known clients | `content-pipeline clients` |
| `help` | Show help and documentation | `content-pipeline help` |

### Run Command Options

| Option | Description | Default |
|--------|------------|---------|
| `--client` | Client name (skip prompt) | Interactive prompt |
| `--content` | Content text or file path | Interactive prompt |
| `--skills` | Specific skills to run | All standard skills |
| `--skip-canva` | Skip Canva push step | false |
| `--skip-drive` | Skip Drive upload step | false |
| `--dry-run` | Show what would happen without executing | false |
| `--verbose` | Show detailed execution output | false |

---

## Interactive Mode

### Step-by-Step Guided Flow

```
$ content-pipeline run

┌──────────────────────────────────────────┐
│         CONTENT PIPELINE v2.0            │
│                                          │
│  Step 1 of 3: Select Client              │
│                                          │
│  Type client name (or 'list' to browse): │
│  > acme                                  │
│                                          │
│  Found: Acme Corp                        │
│  Is this correct? (Y/n): Y               │
│                                          │
│  Step 2 of 3: Add Content                │
│                                          │
│  How would you like to add content?      │
│  1. Paste text                           │
│  2. Load from file                       │
│  3. Use content from clipboard           │
│                                          │
│  Select (1-3): 1                         │
│                                          │
│  Paste content below:                    │
│  > [content pasted]                      │
│                                          │
│  Step 3 of 3: Confirm Pipeline           │
│                                          │
│  Client:   Acme Corp                     │
│  Content:  342 words                     │
│  Pipeline: Standard                      │
│  Skills:   Visual Architect → Carousel   │
│            → Post Optimizer              │
│  Output:   Canva + Google Drive          │
│                                          │
│  Start pipeline? (Y/n): Y               │
└──────────────────────────────────────────┘
```

### Batch Mode Interface

```
$ content-pipeline batch

┌──────────────────────────────────────────┐
│         BATCH MODE                       │
│                                          │
│  How would you like to add clients?      │
│  1. Type client names (comma-separated)  │
│  2. Load from CSV file                   │
│  3. Run all clients with pending content │
│                                          │
│  Select (1-3): 1                         │
│                                          │
│  Enter client names:                     │
│  > Acme Corp, Beta Inc, Gamma Solutions  │
│                                          │
│  Found 3 clients with pending content:   │
│  ✓ Acme Corp — 2 posts pending           │
│  ✓ Beta Inc — 1 carousel pending         │
│  ✓ Gamma Solutions — 3 posts pending     │
│                                          │
│  Start batch run? (Y/n): Y              │
└──────────────────────────────────────────┘
```

---

## Output Display

### Progress Visualization

```
Running pipeline for Acme Corp...

Step                    Progress                Time     Status
────                    ────────                ────     ──────
Visual Architect        ████████████████████    28s      ✓ Done
Carousel Builder        ██████████████░░░░░░    22s      ⟳ Running
Post Optimizer          ░░░░░░░░░░░░░░░░░░░░    —       ◯ Queued
Canva Push              ░░░░░░░░░░░░░░░░░░░░    —       ◯ Queued
Drive Upload            ░░░░░░░░░░░░░░░░░░░░    —       ◯ Queued
```

### Completion Summary

```
┌─────────────────────────────────────────────────────────────┐
│  ✓ PIPELINE COMPLETE — Acme Corp                           │
│                                                             │
│  Duration: 1 minute 45 seconds                              │
│                                                             │
│  Assets Created:                                            │
│  ├── Image Prompts:    image-prompts-leadership-2026-04.md  │
│  ├── Carousel Brief:   carousel-brief-leadership-2026-04.md │
│  └── Optimized Post:   post-optimized-leadership-2026-04.md │
│                                                             │
│  Destinations:                                              │
│  ├── Canva:  https://canva.com/design/DAxxxxxxx             │
│  └── Drive:  /Clients/Acme Corp/2026-04/                    │
│                                                             │
│  Next steps:                                                │
│  1. Take image prompts into Manus for image generation      │
│  2. Review carousel in Canva — make visual adjustments      │
│  3. Final QA before publishing                              │
└─────────────────────────────────────────────────────────────┘
```

### Error Display (Human-Friendly)

```
┌─────────────────────────────────────────────────────────────┐
│  ⚠ PIPELINE PARTIAL — Gamma Solutions                       │
│                                                             │
│  3 of 4 steps completed. 1 issue found:                     │
│                                                             │
│  ✓ Visual Architect — Done                                  │
│  ✓ Carousel Builder — Done                                  │
│  ✗ Canva Push — FAILED                                      │
│    Reason: Could not find Canva workspace for this client   │
│    Fix: Ask admin to create workspace, then run:            │
│         content-pipeline retry gamma --step canva           │
│  ✓ Drive Upload — Done                                      │
│                                                             │
│  All outputs saved to Drive. Only Canva needs re-running.  │
└─────────────────────────────────────────────────────────────┘
```

---

## Configuration

### Config File Structure

```
config/
├── pipeline.yaml          # Pipeline settings
├── clients.yaml           # Client list and preferences
├── skills.yaml            # Skill file paths and order
└── mcp-connections.yaml   # MCP endpoint configurations
```

### Pipeline Configuration

| Setting | Description | Default |
|---------|------------|---------|
| `default_skills` | Skills to run in standard pipeline | [visual, carousel, post] |
| `parallel_workers` | Number of batch workers | 3 |
| `output_directory` | Local output path | ./output |
| `log_directory` | Run log path | ./logs |
| `retry_count` | Retries on failure | 3 |
| `canva_enabled` | Push to Canva | true |
| `drive_enabled` | Upload to Drive | true |
| `notifications` | Send Slack/email alerts | true |

---

## Accessibility for Non-Technical Users

### Onboarding Checklist

```
New designer setup:
  ✓ Install tool (one command)
  ✓ Run setup wizard (guided prompts)
  ✓ Test with sample content
  ✓ Run first real pipeline
  ✓ Review quick reference card

Total setup time: ~10 minutes
```

### Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│               QUICK REFERENCE CARD                           │
│                                                             │
│  RUN FOR ONE CLIENT:     content-pipeline run               │
│  RUN BATCH:              content-pipeline batch             │
│  CHECK STATUS:           content-pipeline status            │
│  VIEW RECENT LOGS:       content-pipeline log               │
│  LIST CLIENTS:           content-pipeline clients           │
│  GET HELP:               content-pipeline help              │
│                                                             │
│  KEYBOARD:                                                  │
│  Ctrl+C = Cancel current run                                │
│  Tab = Autocomplete client names                            │
│  ↑/↓ = Browse previous commands                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — an AI Agent Developer who builds intuitive CLI tools for non-technical teams to operate AI pipelines.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`CLI Content Pipeline` `Designer-Friendly CLI` `AI Pipeline Interface` `Content Production Tool` `Non-Technical AI Tool` `Command Line Content Automation` `Batch Processing CLI` `Production Pipeline Interface` `Claude Code CLI Tool` `AI Agent Developer` `Content Manager Tool` `Pipeline Management Interface` `Interactive CLI Tool` `User-Friendly AI Automation` `DevOps Content Pipeline`
