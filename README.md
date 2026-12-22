# Auri Nails

Auri Nails is the website of a nail studio near Salzburg, in German and
English, with online booking. It consists of two static sites and has no server
to maintain. AI agents write most of the code. Automated checks, review agents
and a person decide what goes live.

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

| Problem | Decision |
|---|---|
| Nobody at the studio can maintain a server | Both sites are static Astro pages on Cloudflare. Coding agents also work well with Astro. |
| The studio needs online booking, but not a booking system to operate | Cal.com hosts it. Self-hosting would save a few euros a month, but someone would have to handle backups, updates and security permanently. |
| A redirect to Cal.com takes customers away from the studio's menu, language switch and privacy notice | Cal.com is embedded in the studio's own page. If it does not load, customers get a direct link. |
| Prices appear in two languages and can drift apart | Each price is stored once. The build fails if a "from" price does not match the cheapest option. |
| Visitor tracking brings legal duties and a consent banner | The main site does not track visitors. The studio accepts that it has no visitor statistics. |

## Agent workflow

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

| Problem | Control |
|---|---|
| An agent reports success, but a build or test fails | `npm run check` runs 10 steps and ends with one pass or fail line. `AGENTS.md` accepts a change only after a pass. |
| All tests pass, but part of the ticket is missing | One review agent compares the diff with the ticket and lists missing, wrong or unrequested changes. A second one checks the project rules. |
| Long test logs fill the coding agent's context | A subagent on a smaller model runs the checks and returns only the failures. |
| An agent ignores a written rule | For the two most critical rules, a hook blocks the command: no pushes to `main`, no access to `.env` files. |
| A new session does not know earlier decisions | A one-page `AGENTS.md` links to the glossary and the decision records. |
| A refactor changes a page by accident | A script opens every page before and after the change, at desktop and phone width, and compares text, links and styles. |

## Content assistant

The studio owner writes her posts with a separate assistant, a ChatGPT Project
that is configured in the same repository. She works in her own language. The
assistant writes the English and German versions separately, from the same
facts, so neither is a literal translation.

Instructions, confirmed facts, brand guidance and examples are separate files.
There are 13 test cases. For example, one checks that the assistant does not
invent a client's reaction. She uses the assistant for all her posts.

## Limits

- The hook catches accidental commands. An agent could still work around it.
- The release script has an emergency option that skips the checks.
- The test cases of the content assistant run by hand.

## Work with AI

AI agents wrote most of the code. I chose the scope, the architecture and the
services, and I accept each change before its ticket closes. The source code is
private because it belongs to a running business.
