# Auri Nails

Auri Nails is the website of a nail studio near Salzburg, in German and
English, with online booking. It consists of two static sites and has no server
to maintain. AI agents build it under rules that the repository enforces.

<h3 align="center"><a href="https://aurinails.com/">💅 Visit the live site →</a></h3>

<img src="images/site.png" alt="The Auri Nails home page on a desktop and a phone." width="800">

## Architecture

```mermaid
---
config:
  flowchart:
    curve: linear
    padding: 28
    nodeSpacing: 56
    rankSpacing: 64
    wrappingWidth: 400
---
flowchart TD
    R["<b>Monorepo</b><br>Astro, TypeScript,<br>validated YAML content"] --> G["<b>Release gate</b><br>Type checks, builds, browser tests,<br>dependency audit"]
    G --> M["<b>Main site</b><br>Static, no third-party requests"]
    G --> B["<b>Booking site</b><br>Static shell, separate<br>security policy"]
    B --> C["<b>Cal.com</b><br>System of record for services,<br>availability and bookings"]

    classDef default fill:#D4D4D2,stroke:#D4D4D2,stroke-width:3px,color:#111111
    classDef focus fill:#2B2B2A,stroke:#F2F2F0,stroke-width:3px,color:#FFFFFF
    classDef external fill:#F2F2F0,stroke:#7A7A78,stroke-width:3px,stroke-dasharray:6 4,color:#111111
    linkStyle default stroke:#7A7A78,stroke-width:3px
    class G focus
    class C external
```

Cloudflare Pages hosts both sites as static files. The two sites share
components, content and design tokens. Each has its own address and security
headers, so only the booking site can load Cal.com. The repository holds no
booking data and no Cal.com API keys.

## Technical choices

| Choice | Reason | Trade-off |
|---|---|---|
| Static Astro sites | No server upkeep, and coding agents build reliably with Astro | Dynamic features need an external service |
| Hosted Cal.com | Self-hosting needed about 12 tickets of setup, then permanent upkeep | Booking depends on an external provider |
| Cal.com inside the studio's own page | A redirect left no place for privacy information, menu and language switch | The page depends on how the embed behaves |
| Texts and prices in content files | One place for each text and price. A contradictory price list stops the build | More structure than a small site normally needs |
| No tracking on the main site | A short privacy policy and no cookie banner | The site itself gives no visitor statistics |

## AI patterns

```mermaid
---
config:
  flowchart:
    curve: linear
    padding: 28
    nodeSpacing: 56
    rankSpacing: 64
    wrappingWidth: 400
---
flowchart TD
    T["<b>Ticket</b><br>Scope and acceptance criteria"] --> I["<b>Coding agent</b><br>Implementation under<br>repository rules"]
    I --> K["<b>Check agent</b><br>Small model,<br>10 automated checks"]
    I --> P["<b>Review agents</b><br>Separate reviews against<br>standards and specification"]
    I -.-> X["<b>Blocked by hook</b><br>Direct push to production,<br>access to secrets"]
    K --> H["<b>Human acceptance</b><br>Guided walkthrough,<br>tests on a real phone"]
    P --> H
    H --> G["<b>Release gate</b><br>Full re-run of all checks<br>on GitHub"]

    classDef default fill:#D4D4D2,stroke:#D4D4D2,stroke-width:3px,color:#111111
    classDef frame fill:#D4D4D2,stroke:#111111,stroke-width:4px,color:#111111
    classDef focus fill:#2B2B2A,stroke:#F2F2F0,stroke-width:3px,color:#FFFFFF
    classDef special fill:#FF5F00,stroke:#FF5F00,stroke-width:3px,color:#111111
    linkStyle default stroke:#7A7A78,stroke-width:3px
    class H focus
    class X special
    class G frame
```

| Pattern | Implementation | Purpose |
|---|---|---|
| Verifiable "done" | One command runs type checks, builds, browser tests and a dependency audit | An agent cannot declare its own work finished |
| Separate reviewers | Two agents without file-editing tools review each change before the commit | The agent that wrote the code does not judge it alone |
| Model for each task | A small model runs the checks, and a larger model reviews | Lower cost, and less test output in the main conversation |
| Enforced rules | A hook blocks access to secret files and direct pushes to the live branch. The hook has its own tests | Critical rules do not depend on the agent's memory |
| Shared context | A one-page `AGENTS.md`, a glossary and decision records | Each session starts with the same rules and terms |
| Proof for refactors | A script compares every built page before and after, at desktop and phone width | A refactor must show zero differences |

## Content assistant

The studio owner writes her posts with a separate assistant, a ChatGPT Project
that is configured in the same repository. She works in her own language. The
assistant writes the English and German versions separately, from the same
facts, so neither is a literal translation.

Instructions, confirmed facts, brand guidance and examples are separate files.
There are 13 test cases. For example, one checks that the assistant does not
invent a client's reaction. She uses the assistant for all her posts.

## Limits

- The hook stops honest mistakes. It is not a security sandbox.
- The release script has an emergency option that skips the checks.
- The test cases of the content assistant run by hand.

## Work with AI

AI agents wrote most of the code. I chose the scope, the architecture and the
services, and I accept each change before its ticket closes. The source code is
private because it belongs to a running business.
