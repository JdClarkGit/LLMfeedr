# 🔥 LLMfeedr

### Turn Any URL Into a Production-Ready Codebase.

**LLMfeedr** reverse-engineers websites, GitHub repos, and documentation into deep architectural context — so your AI can build **real software**, not just pretty prototypes.

[![Website](https://img.shields.io/badge/Website-llmfeeder.build-FF6B35?style=for-the-badge)](https://llmfeeder.build)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

## 1. Your Request

**URL:**
```
https://github.com/stripe/stripe-node
```

**QUERY:**
```
"Extract the complete API architecture, authentication patterns, 
error handling, webhook system, and database schema patterns 
so I can build a similar payment platform"
```

→

## 2. Your LLM-Ready Architecture

**API Request (cURL)**
```bash
curl -X POST https://api.llmfeeder.build/v1/extract \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"url": "https://github.com/stripe/stripe-node", "depth": "full"}'
```

**Response (LLM Context)**
```json
{
  "architecture": {
    "pattern": "modular-sdk",
    "entryPoints": ["lib/stripe.js"],
    "coreModules": ["resources/", "lib/autoPagination.js", "lib/Webhooks.js"]
  },
  "authentication": {
    "method": "API key + Bearer token",
    "implementation": "lib/StripeResource.js:42-89",
    "patterns": ["idempotency keys", "versioning headers"]
  },
  "errorHandling": {
    "strategy": "typed-exceptions",
    "classes": ["StripeError", "StripeCardError", "StripeRateLimitError"],
    "retryLogic": "exponential backoff with jitter"
  },
  "webhooks": {
    "verification": "HMAC-SHA256 signature validation",
    "implementation": "lib/Webhooks.js",
    "patterns": ["timestamp tolerance", "replay attack prevention"]
  },
  "buildContext": "// 47KB of LLM-optimized context ready to paste into Cursor/Claude..."
}
```

**Now your AI can build enterprise-grade software — not just a landing page.**

---

## The Problem with AI Coding Today

### 🎨 Tools like Lovable & CreateAnything:
- Great for **landing pages** and simple frontends
- Struggle with **real backends**, databases, authentication
- No understanding of **system architecture**
- Hit a wall when you need **enterprise-grade** software

### 🤖 Raw AI Coding (Claude, Cursor, GPT):
- Powerful, but **context-starved**
- You spend hours **explaining** what you want to build
- Copy-pasting docs, **losing context** mid-conversation
- AI **hallucinates** patterns instead of using proven ones

### 🔥 LLMfeedr:
- Feed your AI the **exact architecture** from production systems
- Build backends, APIs, auth systems, databases — **the hard stuff**
- Your AI **understands** how Stripe, Vercel, or any codebase actually works
- Vibe code **real software** in a fraction of the time

---

## A Radically Simple Workflow

### 1️⃣ Describe
Provide a URL (website, GitHub repo, docs) and tell our AI what architectural patterns, code structures, or systems you want to extract.

### 2️⃣ Generate
Our agent reverse-engineers the source — understanding not just the code, but the **architecture**, **patterns**, and **system design** behind it.

### 3️⃣ Build
Get LLM-optimized context you can feed directly to Cursor, Claude, or any AI to build production-ready software.

---

## What LLMfeedr Extracts

| From | We Extract |
|------|------------|
| **GitHub Repos** | Architecture patterns, module relationships, design decisions, build configs |
| **API Documentation** | Typed schemas, auth flows, rate limiting patterns, SDK structures |
| **Production Websites** | Frontend architecture, component hierarchies, state management patterns |
| **SaaS Products** | System design, feature architectures, integration patterns |
| **Open Source Projects** | Best practices, code conventions, proven implementations |

---

## Built for Real Software

### 🏗️ Backend Architecture
Extract how production systems handle databases, queues, caching, and microservices.

```
URL: https://github.com/calcom/cal.com
Query: "Extract the booking system architecture, database schema, 
       and how they handle timezone conflicts"
```

### 🔐 Authentication & Security
Understand OAuth flows, session management, and security patterns from real implementations.

```
URL: https://github.com/nextauthjs/next-auth
Query: "Extract the complete auth flow, provider patterns, 
       and session handling for a multi-tenant SaaS"
```

### 📊 Data & APIs
Get typed schemas, validation patterns, and API design from production codebases.

```
URL: https://github.com/trpc/trpc
Query: "Extract the type-safe API pattern and how to implement 
       end-to-end typing between frontend and backend"
```

### ⚡ Infrastructure & DevOps
Learn deployment patterns, CI/CD setups, and infrastructure-as-code from the best.

```
URL: https://github.com/vercel/next.js
Query: "Extract the build system architecture and how they handle 
       static generation vs server-side rendering"
```

---

## Example: Building a Payment System

**Without LLMfeedr:**
```
Prompt 1: "Build me a payment system"
AI: *generates basic Stripe checkout*

Prompt 2: "No, I need webhooks"
AI: *adds basic webhook endpoint*

Prompt 3: "How do I verify webhook signatures?"
AI: *generic example, missing edge cases*

Prompt 4: "What about idempotency?"
AI: *hallucinates a pattern*

Prompt 5-47: *endless back and forth*
```

**With LLMfeedr:**
```
1. Extract: github.com/stripe/stripe-node → Full payment architecture context

2. Feed to AI: "Using this Stripe architecture context, build me a 
   complete payment system with webhooks, idempotency, and error handling"

3. Result: Production-ready payment system in one prompt
```

---

## Why Not Just Use Lovable/CreateAnything?

| Capability | Lovable/CreateAnything | LLMfeedr + Your AI |
|------------|----------------------|-------------------|
| Landing pages | ✅ Great | ✅ Great |
| Simple frontends | ✅ Great | ✅ Great |
| Complex backends | ❌ Struggles | ✅ Production-ready |
| Database architecture | ❌ Basic | ✅ Enterprise patterns |
| Authentication systems | ❌ Template-based | ✅ Real implementations |
| API design | ❌ Generic | ✅ Battle-tested patterns |
| System architecture | ❌ Limited | ✅ Deep understanding |
| Microservices | ❌ No support | ✅ Full context |
| DevOps & infrastructure | ❌ None | ✅ Real configs |

**LLMfeedr doesn't replace your AI — it supercharges it with the context needed to build real software.**

---

## Features

| Feature | Description |
|---------|-------------|
| **🔗 Universal Source Support** | GitHub, GitLab, Bitbucket, websites, API docs, anywhere code lives |
| **🧠 Architectural Understanding** | Extracts patterns, not just code — understands *why* things are built that way |
| **📐 System Design Extraction** | Database schemas, API structures, service boundaries, data flows |
| **⚡ Browserless & Fast** | Direct analysis without slow browser automation |
| **🎯 Query-Focused** | Ask for specific patterns and get relevant context, not noise |
| **📦 LLM-Optimized Output** | Formatted perfectly for Claude, GPT, Cursor context windows |
| **🔄 Live Refinement** | Chat with our AI to refine what gets extracted |
| **🔐 Private Repos** | Connect GitHub/GitLab to analyze your own codebases |

---

## Pricing

Choose your plan. All plans include instant extraction, live refinement, and support.

| Plan | Extractions | Features | Price |
|------|-------------|----------|-------|
| **Free** | 10/month | Public repos, surface-level analysis | $0/mo |
| **Hacker** | 100/month | Full depth, private repos | $29/mo |
| **Pro** | 500/month | Priority processing, larger context windows | $99/mo |
| **Team** | 2,000/month | Shared extractions, team dashboard, webhooks | $249/mo |
| **Enterprise** | Unlimited | On-prem, custom integrations, SLA | Contact us |

---

## API Reference

### `POST /v1/extract`

Extract architectural context from any URL.

```bash
curl -X POST https://api.llmfeeder.build/v1/extract \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://github.com/vercel/next.js",
    "query": "Extract the routing system architecture and middleware patterns",
    "depth": "full",
    "maxTokens": 50000
  }'
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | Target URL (GitHub, website, docs) |
| `query` | string | What to extract in plain English |
| `depth` | string | `surface`, `standard`, `full`, `exhaustive` |
| `focus` | array | `["backend", "frontend", "api", "database", "auth", "infra"]` |
| `maxTokens` | number | Limit output for your model's context window |
| `format` | string | `llm-context`, `json`, `markdown` |

### `POST /v1/batch`

Extract from multiple URLs in parallel.

### `GET /v1/extract/:id`

Check extraction status and retrieve results.

### `POST /v1/refine/:id`

Chat with AI to refine an extraction.

---

## Integrations

Works with every AI coding tool:

- **Cursor** — Paste context directly into composer
- **Claude Projects** — Add as project knowledge
- **ChatGPT** — Custom GPT data source
- **Windsurf** — Context enhancement
- **VS Code + Continue** — Context injection
- **Cline** — Automated context loading

---

## Roadmap

- [x] GitHub public repo extraction
- [x] Website architecture analysis
- [x] API documentation parsing
- [ ] GitHub private repos (OAuth)
- [ ] GitLab & Bitbucket support
- [ ] Figma → component architecture
- [ ] Database schema extraction from ORMs
- [ ] Cursor extension (one-click context)
- [ ] VS Code extension
- [ ] Self-hosted option
- [ ] Real-time repo monitoring

---

## The Future of Vibe Coding

We're building LLMfeedr because we believe AI coding is about to change everything — but only if we solve the context problem.

**Lovable and CreateAnything** are great for quick prototypes.  
**LLMfeedr** is for when you're ready to build something real.

Stop explaining architecture to your AI.  
**Feed it the real thing.**

---

## Get Started

```bash
# Install CLI (optional)
npm install -g llmfeedr

# Extract architecture from any repo
llmfeedr extract https://github.com/your-target/repo \
  --query "Extract the authentication system and database schema" \
  --output context.md

# Feed to your AI and build
cursor context.md  # or paste into Claude, ChatGPT, etc.
```

---

<p align="center">
  <strong>LLMfeedr</strong> — From URL to Production Codebase
  <br><br>
  Your AI is ready to build real software.<br>
  <strong>Feed it what it needs.</strong> 🔥
  <br><br>
  <a href="https://llmfeeder.build">llmfeeder.build</a> · 
  <a href="https://twitter.com/llmfeedr">Twitter</a> · 
  <a href="https://discord.gg/llmfeedr">Discord</a>
</p>
