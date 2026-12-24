<img src="assets/profile-banner.png" alt="Patrick Bamber, AI systems builder" width="100%">

### AI systems builder

I build open-source infrastructure for running AI locally and for keeping AI agents inside clear security boundaries. I work in public through open-source tools, hackathons and demos.

Based in the UK. Member of the British Computer Society (MBCS).

## Projects

### [ballastd](https://github.com/PatrickBamber/ballastd)

**In plain terms:** a traffic controller for a computer's memory. When several AI models and other heavy programs want to run on the same machine, ballastd decides which ones may start, so they don't run the machine out of memory or slow it to a crawl.

**Technical:** a daemon (`ballastd`) and CLI (`ballast`) that decide which models, speech services and other heavy workloads may use a machine's memory, and when, so agents and scripts can start and switch workloads without running the machine out of memory. It models memory pools (unified memory on the NVIDIA DGX Spark / GB10 and Apple Silicon, and separate VRAM and RAM on graphics cards), leases workloads, and counts memory as free only after checking it really is. It has a CLI, a web dashboard, a tray icon and an MCP server, and runs on Linux, macOS and Windows. One dashboard can show several linked machines on a map. The dashboard shows all of the memory in one bar, and a click on any part opens its details. For vLLM models it warns before a start that will probably fail for lack of memory, and after a day of readings it can suggest a smaller KV cache for a model that uses little of it. Install it from GitHub as [docs/SETUP.md](https://github.com/PatrickBamber/ballastd/blob/main/docs/SETUP.md) describes. Version [0.6.0](https://github.com/PatrickBamber/ballastd/releases/tag/v0.6.0) (alpha). Apache-2.0.

### NOCALine (coming soon)

**In plain terms:** a desktop app, based on [NVIDIA NOCA](https://github.com/NVIDIA/NOCA), for working with the windows and screens on your computer by voice or by typing. You choose an application window or a whole monitor, then say or type what you want done. A dry-run mode shows the planned action without clicking or typing anything.

**Technical:** a desktop interface based on [NVIDIA NOCA](https://github.com/NVIDIA/NOCA), for targeting an application window or a monitor. It lists open application windows and the connected monitors, and offers a dry-run mode that plans an action without sending input, alongside a live mode. It can use Windows accessibility information to include a window's buttons and text fields, and it supports spoken instructions and spoken replies. NOCALine is still in development and isn't public yet, so there's no repository link for it here.

## Hackathons

I regularly enter AI hackathons. These are my submissions.

### [Home Desk](https://github.com/PatrickBamber/openclaw-homedesk): OpenClaw Challenge Round 2

**In plain terms:** a household helper AI that sorts out refunds and household jobs from a messy inbox, but can't send an email, pay anything or delete a receipt by itself. When you approve a message, you approve those exact words, once: change a single word and it won't send.

**Technical:** a household-admin OpenClaw agent that reads an inbox, matches receipts against each store's refund window, tracks household tasks and drafts a refund claim, while NVIDIA OpenShell enforces what the agent may do. A one-time Content-Bound Permission Slip (`POST /send/<sha256>`) is tied to the SHA-256 of the draft, so a changed draft no longer matches and the send is rejected. Entered in the main track ("All I Want for Clawmas") and the sponsor track ("North Pole Security: Best Implementation of NVIDIA OpenShell"). All demo data is synthetic. MIT.

## Elsewhere

- Portfolio: [Claude portfolio](https://claude.ai/artifact/JreKLRyUGdiJi1EUWjuYQc)
- X: [@WhatsABamber](https://x.com/WhatsABamber)
- YouTube: [@PatrickBamber](https://www.youtube.com/@PatrickBamber)
