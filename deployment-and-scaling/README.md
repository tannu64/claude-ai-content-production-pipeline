# Deployment & Scaling — Infrastructure Guide for AI Content Production Pipelines

> **Production deployment reference** covering local CLI, Docker containerization, cloud VM hosting, and Mac Mini server setups for AI content pipelines — from single-user to enterprise scale.

---

## Table of Contents

- [Deployment Options](#deployment-options)
- [Local CLI Deployment](#local-cli-deployment)
- [Docker Deployment](#docker-deployment)
- [Cloud VM Deployment](#cloud-vm-deployment)
- [Mac Mini Server Deployment](#mac-mini-server-deployment)
- [Environment Configuration](#environment-configuration)
- [Scaling Strategies](#scaling-strategies)
- [Monitoring and Maintenance](#monitoring-and-maintenance)
- [Cost Optimization](#cost-optimization)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Deployment Options

```
┌────────────────────────────────────────────────────────────────┐
│              DEPLOYMENT OPTION COMPARISON                       │
│                                                                │
│  ┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌───────────┐  │
│  │  Local CLI  │ │   Docker    │ │ Cloud VM │ │ Mac Mini  │  │
│  │             │ │             │ │          │ │  Server   │  │
│  │ 1-5 users  │ │ 5-20 users │ │ 20-100+ │ │ 5-30      │  │
│  │ Dev/test   │ │ Production │ │ clients  │ │ clients   │  │
│  │ No infra   │ │ Portable   │ │ Scalable │ │ Low cost  │  │
│  │ $0/month   │ │ $0-50/mo   │ │ $50-200  │ │ One-time  │  │
│  └─────────────┘ └─────────────┘ └──────────┘ └───────────┘  │
└────────────────────────────────────────────────────────────────┘
```

| Feature | Local CLI | Docker | Cloud VM | Mac Mini |
|---------|-----------|--------|----------|----------|
| Setup complexity | Low | Medium | Medium | Medium |
| Portability | No | Yes | Yes | No |
| Always-on | No | Optional | Yes | Yes |
| Scheduled runs | Via OS cron | Docker cron | Cloud scheduler | launchd |
| Multi-user | No | Yes | Yes | Yes |
| Cost | $0 | $0-50/mo | $50-200/mo | $500-800 one-time |
| Best for | Solo designers | Small teams | Large agencies | Cost-sensitive teams |

---

## Local CLI Deployment

### Setup Requirements

```
Prerequisites:
  ├── Node.js 20+ or Python 3.11+
  ├── Claude Code CLI installed
  ├── Anthropic API key
  ├── MCP connections configured (Canva, Drive)
  └── Git (for updates)
```

### Installation Flow

```
Step 1: Install runtime
        │
        ▼
Step 2: Clone pipeline repo
        │
        ▼
Step 3: Install dependencies
        │
        ▼
Step 4: Configure environment variables
        │
        ▼
Step 5: Set up MCP connections
        │
        ▼
Step 6: Run setup wizard
        │
        ▼
Step 7: Test with sample content
        │
        ▼
Ready to use!
```

### Directory Structure

```
content-pipeline/
├── bin/
│   └── content-pipeline          # CLI entry point
├── skills/
│   ├── visual-architect-v4.0.md
│   ├── carousel-visualiser-v2.1.md
│   └── post-optimizer-v3.2.md
├── config/
│   ├── pipeline.yaml
│   ├── clients.yaml
│   └── mcp-connections.yaml
├── output/
│   └── {client}/{date}/
├── logs/
│   └── run-{date}-{time}.json
├── .env                          # API keys (never committed)
└── package.json / requirements.txt
```

---

## Docker Deployment

### Container Architecture

```
┌─────────────────────────────────────────────────────┐
│                  DOCKER HOST                         │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │          content-pipeline:latest               │  │
│  │                                               │  │
│  │  ┌─────────────┐  ┌─────────────────────┐    │  │
│  │  │ Pipeline    │  │ Skill Files         │    │  │
│  │  │ Application │  │ (.md mounted vol)   │    │  │
│  │  └──────┬──────┘  └─────────────────────┘    │  │
│  │         │                                     │  │
│  │  ┌──────▼──────┐  ┌─────────────────────┐    │  │
│  │  │ MCP Client  │  │ Config              │    │  │
│  │  │ Connections │  │ (env vars)          │    │  │
│  │  └─────────────┘  └─────────────────────┘    │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  Volumes:                                           │
│  ├── ./skills:/app/skills (skill files)             │
│  ├── ./config:/app/config (configuration)           │
│  ├── ./output:/app/output (generated files)         │
│  └── ./logs:/app/logs (run logs)                    │
└─────────────────────────────────────────────────────┘
```

### Docker Compose Configuration

```
services:
  ┌─────────────────────────────────────────────┐
  │ content-pipeline                            │
  │   Image: content-pipeline:latest            │
  │   Environment:                              │
  │     ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY} │
  │     CANVA_MCP_TOKEN: ${CANVA_MCP_TOKEN}     │
  │     DRIVE_MCP_TOKEN: ${DRIVE_MCP_TOKEN}     │
  │   Volumes:                                  │
  │     skills, config, output, logs            │
  │   Restart: unless-stopped                   │
  └─────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────┐
  │ redis (optional - for batch queue)          │
  │   Image: redis:7-alpine                     │
  │   Volumes: redis-data                       │
  └─────────────────────────────────────────────┘
```

---

## Cloud VM Deployment

### Provider Comparison

| Provider | Instance Type | Monthly Cost | vCPUs | RAM | Best For |
|----------|-------------|-------------:|------:|----:|---------|
| **AWS EC2** | t3.medium | ~$30 | 2 | 4GB | Enterprise teams |
| **Google Cloud** | e2-medium | ~$25 | 2 | 4GB | Drive-heavy workflows |
| **DigitalOcean** | s-2vcpu-4gb | ~$24 | 2 | 4GB | Simple deployment |
| **Hetzner** | CX31 | ~$8 | 2 | 8GB | Cost-optimized |
| **Railway** | Hobby plan | ~$5 | Shared | 512MB | Minimal workloads |

### Cloud Architecture

```
┌──────────────────────────────────────────────────────┐
│                   CLOUD VM                            │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │              Docker Container                  │  │
│  │                                                │  │
│  │  ┌──────────────┐  ┌────────────────────────┐ │  │
│  │  │ Pipeline App │  │ Cron Scheduler         │ │  │
│  │  │              │  │                        │ │  │
│  │  │ CLI / API    │  │ 9 AM daily batch       │ │  │
│  │  │ endpoint     │  │ Monday weekly report   │ │  │
│  │  └──────────────┘  └────────────────────────┘ │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌──────────────┐  ┌──────────────┐                 │
│  │ Nginx Proxy  │  │ SSL Cert     │                 │
│  │ (if API)     │  │ (Let's Enc)  │                 │
│  └──────────────┘  └──────────────┘                 │
└──────────────────────────────────────────────────────┘
```

---

## Mac Mini Server Deployment

### Why Mac Mini?

```
┌───────────────────────────────────────────────────────┐
│              MAC MINI AS AI SERVER                      │
│                                                       │
│  Advantages:                                          │
│  ✓ One-time cost ($500-800)                           │
│  ✓ No monthly hosting fees                            │
│  ✓ Low power consumption (~10W idle)                  │
│  ✓ Silent operation (no fans in M-series)             │
│  ✓ Native macOS for Claude Code                       │
│  ✓ Always-on for scheduled jobs                       │
│  ✓ Apple Silicon for future local AI models           │
│                                                       │
│  Best for:                                            │
│  • Small agencies (5-30 clients)                      │
│  • Cost-sensitive teams                               │
│  • Teams wanting hardware ownership                   │
│  • Future local model experimentation                 │
└───────────────────────────────────────────────────────┘
```

### Setup Architecture

```
Mac Mini (Apple Silicon)
├── macOS + Docker Desktop
│   └── content-pipeline container
├── launchd (scheduled runs)
│   ├── Daily 9 AM: process pending content
│   └── Weekly Monday: batch all clients
├── SSH access for remote management
├── Screen sharing for troubleshooting
└── UPS for power reliability
```

### Recommended Hardware

| Model | Chip | RAM | Storage | Price | Best For |
|-------|------|-----|---------|------:|---------|
| Mac Mini (base) | M2 | 8GB | 256GB | ~$500 | 1–10 clients |
| Mac Mini (mid) | M2 | 16GB | 512GB | ~$700 | 10–30 clients |
| Mac Mini (pro) | M2 Pro | 16GB | 512GB | ~$1,100 | 30–50 clients |
| Mac Studio | M2 Max | 32GB | 512GB | ~$2,000 | 50+ clients + local AI |

---

## Environment Configuration

### Environment Variables

| Variable | Description | Required |
|----------|------------|----------|
| `ANTHROPIC_API_KEY` | Claude API access key | Yes |
| `CANVA_MCP_TOKEN` | Canva MCP OAuth token | Yes (if using Canva) |
| `DRIVE_MCP_TOKEN` | Google Drive MCP token | Yes (if using Drive) |
| `SLACK_BOT_TOKEN` | Slack notifications | Optional |
| `PIPELINE_ENV` | dev / staging / production | Yes |
| `LOG_LEVEL` | debug / info / warn / error | No (default: info) |
| `MAX_WORKERS` | Parallel batch workers | No (default: 3) |
| `OUTPUT_DIR` | Local output directory | No (default: ./output) |

### Security Checklist

```
✓ API keys in .env file (never committed to git)
✓ .env added to .gitignore
✓ MCP tokens stored in encrypted credential store
✓ SSH key authentication (no password login)
✓ Firewall configured (SSH + HTTPS only)
✓ Regular security updates
✓ Audit logs enabled
✓ Backup strategy in place
```

---

## Scaling Strategies

### Vertical Scaling

```
Level 1: Single worker, sequential processing
  → 10 clients/hour

Level 2: 3 workers, parallel processing
  → 25 clients/hour

Level 3: 5 workers + upgraded API tier
  → 50 clients/hour

Level 4: 10 workers + dedicated instance
  → 100+ clients/hour
```

### Horizontal Scaling

```
Single Server                    Multi-Server
────────────                    ────────────

┌──────────┐                    ┌──────────┐  ┌──────────┐
│ Server 1 │                    │ Server 1 │  │ Server 2 │
│          │                    │          │  │          │
│ All 47   │      ──▶          │ 24       │  │ 23       │
│ clients  │                    │ clients  │  │ clients  │
└──────────┘                    └──────────┘  └──────────┘
```

---

## Monitoring and Maintenance

### Health Checks

```
Automated Health Monitoring:
  ├── API connectivity (every 5 min)
  ├── MCP connection status (every 15 min)
  ├── Disk space (every hour)
  ├── Failed job count (every run)
  └── Token usage tracking (daily summary)
```

### Maintenance Schedule

| Task | Frequency | Description |
|------|-----------|------------|
| Log rotation | Daily | Archive old logs, keep 30 days |
| Credential refresh | Monthly | Rotate MCP tokens |
| Dependency update | Monthly | Update packages/containers |
| Skill audit | Quarterly | Review and update skill files |
| Backup verify | Monthly | Test backup restoration |
| Performance review | Monthly | Analyze run times, optimize |

---

## Cost Optimization

### Total Cost of Ownership

| Component | Monthly Cost (47 Clients) |
|-----------|-------------------------:|
| **Anthropic API** | $50–150 (depends on volume) |
| **Hosting** | $0–50 (depends on option) |
| **Canva Pro** | Existing subscription |
| **Google Workspace** | Existing subscription |
| **Total** | **$50–200/month** |

### Cost vs. Manual Labor

```
Manual process:
  47 clients × ~25 min/asset × 22 assets/client = ~430 hours/month
  At $25/hour = $10,750/month in labor

Pipeline process:
  Infrastructure: ~$100/month
  Designer QA time: ~80 hours/month = $2,000/month
  Total: ~$2,100/month

Monthly savings: ~$8,650 (80% reduction)
Annual savings: ~$103,800
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — an AI Agent Developer who deploys production-ready content automation infrastructure using Docker, cloud VMs, and Mac Mini servers.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`AI Pipeline Deployment` `Docker AI Deployment` `Cloud VM AI Infrastructure` `Mac Mini AI Server` `Content Pipeline Infrastructure` `AI Production Deployment` `Docker Compose AI` `Cloud AI Hosting` `Scalable Content Pipeline` `DevOps AI Pipeline` `AI Agent Developer` `Production AI Infrastructure` `Cost-Optimized AI Hosting` `Claude Code Deployment` `Enterprise AI Scaling`
