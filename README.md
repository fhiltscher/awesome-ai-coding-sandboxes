# Awesome AI Coding Sandboxes [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of sandboxing and isolation solutions for running the code of autonomous **AI coding agents** (Claude Code, Codex, OpenHands, and friends) — organized **by security posture first**: how strong the isolation boundary is, and what the agent can still reach beyond it.

AI coding agents run arbitrary, model-generated commands. The hard part isn't speed — it's the **security boundary** (isolation) and what the agent can still do through it (**network egress, secrets**), plus **durable workspace state** for long tasks. This list ranks on those, not boot-time benchmarks.

<!-- Keep this date in sync with last_modified_at in _config.yml — it drives
     <lastmod> in sitemap.xml and dateModified in the JSON-LD graph. -->
_Last updated: 2026-12-17 · Actively maintained — PRs welcome._

## Contents

- [Comparison matrix](#comparison-matrix)
- [What the data shows](#what-the-data-shows)
- [Why security-posture-first](#why-security-posture-first)
- [VMs & microVMs](#vms--microvms)
- [Containers & gVisor](#containers--gvisor)
- [Process & namespace sandboxes](#process--namespace-sandboxes)
- [Filesystem & WebAssembly sandboxes](#filesystem--webassembly-sandboxes)
- [Isolation building blocks](#isolation-building-blocks)
- [Adjacent](#adjacent)

## Comparison matrix

**Isolation tier:** microVM (own kernel) > gVisor (user-space kernel) > container (shared kernel) > process.
**Egress control** = can outbound network be restricted — NOT whether it _has_ network. `deny-default` / `allowlist` / `configurable` / `full-by-default` / `none`.
**Secrets** = `brokered` (creds kept OUT via proxy) vs `env-in` (injected). Sorted by isolation tier, then egress strength.
**Abbrev.:** eph = ephemeral · pers = persistent · Prop. = proprietary.

| Project                                                                      | Isolation                             | Egress control                | Secrets             | Self-host / Managed     | State        | License            |
| ---------------------------------------------------------------------------- | ------------------------------------- | ----------------------------- | ------------------- | ----------------------- | ------------ | ------------------ |
| [Cleanroom](https://github.com/buildkite/cleanroom)                          | Firecracker µVM                       | **deny-default**              | brokered            | Self-host               | eph          | MIT                |
| [smolvm (smol-machines)](https://github.com/smol-machines/smolvm)            | libkrun µVM                           | **deny-default**              | brokered            | Self-host               | both         | Apache             |
| [Leap0](https://leap0.dev)                                                   | Firecracker µVM                       | **deny-default** (allowlist)  | brokered            | Both                    | both         | Prop.              |
| [InstaVM](https://instavm.io)                                                | Firecracker µVM                       | **deny-default** (allowlist)  | brokered            | Both                    | both         | Prop.              |
| [Mitos](https://github.com/mitos-run/mitos)                                  | Firecracker µVM (Kubernetes)          | **deny-default**              | brokered            | Both                    | pers         | Apache             |
| [ainclave](https://ainclave.com)                                             | Firecracker µVM                       | **deny-default**              | brokered[^ainclave] | Managed                 | ?            | Prop.              |
| [microsandbox](https://github.com/superradcompany/microsandbox)              | libkrun µVM                           | configurable (deny opt.)      | brokered            | Self-host (+cloud beta) | pers         | Apache             |
| [Superserve](https://superserve.ai)                                          | Firecracker µVM                       | configurable (allowlist)      | brokered            | Both                    | both         | Apache             |
| [InstaBox](https://instabox.sh)[^instabox]                                   | Firecracker µVM                       | configurable (allowlist)      | brokered            | Managed                 | pers         | Prop.              |
| [Sprites (Fly.io)](https://fly.io/sprites)[^sprites]                         | Firecracker µVM                       | configurable (allowlist)      | brokered            | Managed                 | pers         | Prop.              |
| [CreateOS Sandbox](https://createos.sh/products/sandbox)[^createos]          | Firecracker µVM                       | configurable (allowlist)      | env-in              | Managed                 | both         | Prop.              |
| [Islo](https://islo.dev)                                                     | Cloud Hypervisor µVM                  | configurable (allow/deny)     | brokered            | Both (BYOC)             | both         | Prop.              |
| [Declaw](https://declaw.ai)                                                  | Firecracker µVM                       | configurable (allow/deny, L7) | brokered            | Both (BYOC)             | both         | Prop.              |
| [CubePod](https://github.com/cubeplexai/cubepod)[^cubepod]                   | Kata µVM (Kubernetes)                 | configurable (allow/deny)     | brokered            | Self-host               | pers         | Apache             |
| [kosa8](https://kosa8.com)[^kosa8]                                           | VZ/Cloud Hypervisor µVM               | configurable (allow/deny)     | brokered            | Both                    | both         | Prop.              |
| [OmniRun](https://omnirun.io)                                                | Firecracker µVM                       | configurable (allow/deny)     | env-in              | Both                    | eph          | Prop.              |
| [Vercel Sandbox](https://github.com/vercel/sandbox)                          | Firecracker µVM                       | configurable (deny-all)       | brokered            | Managed                 | eph          | Prop.              |
| [BoxLite](https://github.com/boxlite-ai/boxlite)                             | KVM/HVF µVM                           | configurable (allowlist)      | brokered            | Self-host               | pers         | Apache             |
| [OpenComputer](https://opencomputer.dev)                                     | KVM full VM                           | configurable (allowlist, L7)  | brokered            | Both                    | pers         | Apache             |
| [Blaxel](https://blaxel.ai)                                                  | µVM                                   | configurable (preview)        | brokered            | Managed                 | pers         | Prop.              |
| [Qbox](https://qbox.sh)                                                      | Firecracker µVM                       | configurable                  | env-in              | Self-host               | eph          | unverified         |
| [Katakate (k7)](https://github.com/Katakate/k7)                              | Kata+FC µVM (K3s)                     | configurable (allowlist)      | env-in              | Self-host               | eph          | Apache             |
| [AgentENV](https://github.com/kvcache-ai/AgentENV)[^agentenv]                | Firecracker µVM                       | full-by-default (cfg)         | env-in              | Self-host               | both         | MIT                |
| [Freestyle](https://freestyle.sh)                                            | Full VM/KVM                           | configurable (on/off)         | unverified          | Managed                 | both         | Prop.              |
| [getrollouts](https://getrollouts.dev)[^getrollouts]                         | Firecracker µVM                       | full-by-default (allowlist)   | env-in              | Managed                 | both         | Prop.              |
| [E2B](https://e2b.dev)                                                       | Firecracker µVM                       | full-by-default (cfg)         | env-in              | Both                    | eph[^resume] | Apache             |
| [briq](https://briq.cloud)[^briq]                                            | Firecracker µVM                       | full-by-default               | brokered            | Managed                 | pers         | Prop.              |
| [Northflank](https://northflank.com)                                         | Kata+FC µVM                           | full-by-default               | env-in              | Both (BYOC)             | pers         | Prop.              |
| [Arrakis](https://github.com/abshkbh/arrakis)                                | Cloud Hypervisor µVM                  | full-by-default               | env-in              | Self-host               | pers         | AGPL               |
| [virtax](https://github.com/boxd-sh/virtax)[^virtax]                         | KVM µVM (own Rust VMM)                | full-by-default (allow/deny)  | env-in              | Self-host               | pers         | Prop. (SDK Apache) |
| [SmolVM (Celesto AI)](https://github.com/CelestoAI/SmolVM)                   | Firecracker+QEMU µVM                  | full-by-default (allowlist)   | env-in              | Self-host               | both         | Apache             |
| [Morph](https://morph.so)                                                    | µVM (VMM n/s)                         | full-by-default               | env-in              | Both                    | both         | Prop.              |
| [Tensorlake](https://tensorlake.ai)                                          | Firecracker+CH µVM                    | full-by-default (allow/deny)  | env-in              | Both (BYOC)             | both         | Prop.              |
| [Runtime](https://withruntime.com)                                           | VM (own kernel)                       | full-by-default (allow/deny)  | brokered            | Managed                 | both         | Prop. (SDK Apache) |
| [Box (ascii.dev)](https://box.ascii.dev)                                     | Linux VM                              | full-by-default               | env-in              | Managed                 | pers         | Prop.              |
| [Novita](https://novita.ai/sandbox)                                          | Firecracker µVM                       | full-by-default               | env-in              | Managed                 | both         | Prop.              |
| [flockvm](https://flockvm.com)[^flockvm]                                     | Firecracker µVM                       | full-by-default               | env-in              | Managed                 | pers         | Prop.              |
| [Workpaper](https://workpaper.co)                                            | VM (own kernel)                       | full-by-default[^workpaper]   | env-in              | Managed                 | pers         | Prop.              |
| [Lizard Sandboxes](https://lizard.build/sandboxes)                           | Firecracker µVM                       | ?                             | env-in              | Managed                 | both         | Prop. (SDK Apache) |
| [Tuist Sandboxes](https://tuist.dev/en/docs/guides/features/sandboxes)       | Firecracker µVM; macOS VM             | none[^tuist]                  | env-in              | Managed                 | pers         | MIT, MPL           |
| [Baponi](https://baponi.ai)                                                  | Container (seccomp+cgroups, zero-cap) | **deny-default**              | brokered            | Both                    | both         | Prop.              |
| [PeerFoundry](https://peerfoundry.ai)[^peerfoundry]                          | Container (kernel n/s)                | **deny-default**              | ?                   | Managed                 | partial      | Prop. (SDK MIT)    |
| [StrataBox](https://github.com/stratabox/stratabox)[^stratabox]              | Container (opt. Firecracker/QEMU)     | **deny-default** (allowlist)  | env-in              | Self-host               | both         | MIT/Apache         |
| [OpenSandbox](https://github.com/alibaba/OpenSandbox)                        | Container (opt. gVisor/Kata/FC)       | configurable (deny avail.)    | brokered            | Self-host               | eph          | Apache             |
| [Cloudflare Sandboxes](https://developers.cloudflare.com/sandbox/)           | VM-backed container                   | configurable (deny avail.)    | brokered            | Managed                 | both         | Prop.              |
| [Daytona](https://daytona.io)                                                | Container (ded. kernel)               | configurable (tier-gated)     | brokered            | Both                    | pers         | AGPL               |
| [Hotcell](https://github.com/directionally-local/hotcell)[^hotcell]          | Container (opt. FC/VZ µVM)            | configurable                  | brokered            | Self-host               | both         | Apache             |
| [AIO Sandbox](https://github.com/agent-infra/sandbox)                        | Container (Docker)                    | configurable (proxy)          | env-in              | Self-host               | eph          | Apache             |
| [Modal](https://modal.com)                                                   | gVisor                                | full-by-default (cfg)         | env-in              | Managed                 | eph          | Prop.              |
| [Beam](https://beam.cloud)                                                   | gVisor + runc                         | full-by-default (cfg)         | env-in              | Both                    | pers         | AGPL               |
| [boxfork](https://github.com/mvplab-ai/boxfork)[^boxfork]                    | gVisor (container fallback)           | full-by-default               | env-in              | Self-host               | both         | Apache             |
| [Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | gVisor/Kata (pluggable)               | none (delegated)              | env-in              | Self-host (Kubernetes)  | pers         | Apache             |
| [OpenHands](https://github.com/OpenHands/OpenHands)                          | Container (Docker)                    | none                          | env-in              | Both                    | both         | MIT                |
| [BrowserPod](https://browserpod.io)[^browserpod]                             | WebAssembly (browser)                 | configurable (Edge allowlist) | ?                   | Both (self-host: Ent.)  | both         | Prop.              |

## What the data shows

**Restricted-by-default egress is the minority.** Deny-by-default: **Cleanroom, smolvm (smol-machines), Leap0, InstaVM, Mitos, ainclave, Baponi, StrataBox, PeerFoundry**. Twenty-three offer _configurable_ egress (opt-in), and the rest ship open outbound or delegate/none (Modal, Beam, briq, Northflank, Arrakis, virtax, Box, Morph, Tensorlake, Runtime, Novita, Workpaper, flockvm, Tuist Sandboxes, Kubernetes Agent Sandbox, OpenHands, getrollouts, boxfork). _Isolation is common; egress control is not._

**Secrets brokering (creds kept out of the sandbox)** is now a real cluster: Cleanroom, smolvm, Leap0, InstaVM, Mitos, ainclave, Superserve, InstaBox, Sprites, Islo, Declaw, kosa8, Vercel Sandbox, BoxLite, OpenComputer, CubePod, Blaxel, microsandbox, briq, Runtime, Baponi, OpenSandbox, Cloudflare, Daytona, Hotcell. Env-in: AgentENV, E2B, Modal, Northflank, Beam, Arrakis, virtax, SmolVM (Celesto), Qbox, Katakate, Morph, Tensorlake, Box, Novita, Workpaper, AIO Sandbox, Kubernetes Agent Sandbox, OpenHands, OmniRun, CreateOS Sandbox, Tuist Sandboxes, flockvm, getrollouts, Lizard Sandboxes, boxfork, StrataBox.

**The strong-posture set** (µVM/VM **and** restricted egress **and** brokered secrets) is small: **Cleanroom, smolvm (smol-machines), Leap0, InstaVM, Mitos, ainclave** — plus Superserve/InstaBox/Sprites/Islo/Declaw/kosa8/OpenComputer/CubePod on configurable egress. That's the bar to beat.

**EU data-residency** is offered by four _managed_ entries — **Box (ascii.dev)** (DE/FI/FR), **OmniRun** (Hetzner/DE), **flockvm** (OVHcloud/FR) and **ainclave** (bare metal, EU). Self-hostable tools (Mitos, Cleanroom, microsandbox, smolvm, …) can additionally be run in the EU _by you_. Still a minority across 54 providers.

**Control-plane reachable from inside** (the "front desk" risk): Sprites documents an in-sandbox management API (reachable); Modal documents it is _not_. Others undocumented.

**Control-plane authentication:** AgentENV currently has no built-in API authorization. Its maintainers explicitly require deployment on a trusted network or behind an authorization proxy.

### How these values were verified

Every cell traces back to the project's own documentation or source repository — not to blog posts, not to vendor comparisons, not to an earlier revision of this list. Where a project documents nothing, the cell says `?` rather than a guess: an honest gap is more useful than a confident error. Contributors quote the supporting phrase in the pull request so a reviewer can check the claim without repeating the research, and the matrix is the single source for [`_data/sandboxes.json`](https://github.com/fhiltscher/awesome-ai-coding-sandboxes/blob/main/_data/sandboxes.json), which CI regenerates and diffs on every change — the structured data this page publishes cannot silently drift from the table above.

### What this ranking does not measure

It reads documentation, not implementations. A **deny-default** cell means the project _documents_ deny-by-default egress; it is not the result of a penetration test, and no escape research was done for this list. Cold-start latency, throughput, pricing, SDK ergonomics and language coverage are deliberately absent — they are covered well elsewhere, and they are not what fails when an agent gets prompt-injected.

A strong row also does not equal a safe deployment. Brokered secrets still require the broker to be configured; an allowlist is only as tight as its entries; a µVM with a mounted host directory has traded its boundary away. Read the matrix as a shortlist filter, then read the docs of the two or three candidates that survive it.

## Why security-posture-first

Community consensus (HN, Reddit, the security literature) is blunt: **containers are not a trust boundary** for untrusted agent code, and **isolation alone "solves the easiest problem"** — the real risk is an agent with legitimate access exfiltrating data via network egress or leaked credentials (prompt injection). So we rank on the boundary _and_ what crosses it, not on cold-start milliseconds (which matter only for ephemeral/high-concurrency workloads, not long-running coding agents).

Key nuance: almost every sandbox _has_ outbound network — that's the problem, not a feature. The differentiator is whether egress can be **default-denied and allowlisted**, and whether **secrets are brokered so the sandbox never holds them**. A strong microVM with unrestricted network still lets a prompt-injected agent phone home with your code — isolation and egress control are **orthogonal**.

## VMs & microVMs

Strongest isolation (own kernel per sandbox), built on Firecracker, libkrun, and Cloud Hypervisor. The verified µVM entries are in the comparison matrix above; the list below adds open-source projects not (yet) in the matrix.

- [Vibe](https://github.com/lynaghk/vibe)
- [Volant](https://github.com/0xchasercat/volant)
- [Netclode](https://github.com/angristan/netclode)
- [Chamber](https://github.com/cirruslabs/chamber)
- [Matchlock](https://github.com/jingkaihe/matchlock)
- [Gondolin](https://github.com/earendil-works/gondolin)
- [Mudroom](https://github.com/Kernel-Hunter/mudroom) - Runs coding agents in a Linux micro-VM per session (Apple's `container` on Apple-silicon Macs) on a copy-on-write clone of the project, with outbound traffic limited to an allowlist proxy and an nftables firewall inside the VM; early prototype.
- [virtx](https://github.com/brekkylab/virtx) - Runs code in disposable libkrun microVMs (KVM, Hypervisor.framework or Windows Hypervisor Platform) from Python, Node.js or Rust, with no Docker or daemon; outbound network is on by default and can be switched off per sandbox.

## Containers & gVisor

Shared-kernel isolation; faster, weaker boundary — built on gVisor and Kata Containers. Verified entries are in the matrix above; the list below adds open-source projects not (yet) in the matrix.

- [llm-sandbox](https://github.com/vndee/llm-sandbox) - Python library that runs LLM-generated code on Docker, Podman or Kubernetes backends.
- [MCP Runner](https://github.com/abir-taheer/mcp-runner) - Runs dockerized MCP servers as ephemeral, multi-tenant deployments on the gVisor runtime.
- [Kilntainers](https://github.com/Kiln-AI/Kilntainers) - MCP server that gives every agent an ephemeral Linux container for shell commands.
- [packnplay](https://github.com/obra/packnplay) - Launches Claude Code, Codex or Gemini in per-worktree Docker containers; no introspection or access control.
- [yolobox](https://github.com/finbarr/yolobox) - Container wrapper that grants the agent full sudo inside while keeping the host home directory out of reach.
- [vibebin](https://github.com/jgbrwn/vibebin) - Self-hosted Incus/LXC platform for persistent agent sandboxes, with Caddy and direct SSH routing.
- [Leash](https://github.com/strongdm/leash) - Wraps agents in containers and enforces Cedar policies on their activity; experimental container-free mode on macOS.
- [clampdown](https://github.com/89luca89/clampdown) - Hardened container sandbox with an egress-filtering sidecar and an auth proxy that keeps API keys out of the agent container.
- [code-on-incus](https://github.com/mensfeld/code-on-incus) - Gives each agent its own Incus system container with root, systemd and Docker inside.
- [clawker](https://github.com/schmitthub/clawker) - Self-hosted Docker sandboxes for coding agents, running behind an egress filter.
- [AirlockAI](https://github.com/larytet-py/AirlockAI) - Runs Claude Code in Docker containers (optional gVisor) on an internal network with no route out; the only exit is a per-session gateway that exposes approved infrastructure tools (kubectl, SSH, Jira, Airflow) and holds the credentials. Early-stage.
- [Cleat](https://github.com/cleatdev/cleat) - Runs Claude Code in one Docker container per project on the shared host kernel, leaving the host home directory unmounted and mounting SSH keys, Git identity, GitHub auth and the Docker socket only through opt-in capabilities.
- [RayTrace](https://github.com/RayTrace-Inc/RayTrace) - Runs coding agents (Claude Code, Codex, Gemini CLI, OpenCode, Hermes) in a Docker container under gVisor inside a Lima VM; a collector outside the sandbox records commands, exit codes, file changes and network connections.
- [co:op](https://github.com/AndrewDryga/coop) - Runs Claude Code, Codex and other CLI agents in a local Docker or Apple Container box with filtered egress to approved hosts, secret files hidden, and provider tokens added to requests from outside the container.
- [AEGIS by 100monkeys.ai](https://github.com/100monkeys-ai/aegis-orchestrator) - Self-hosted agent orchestrator that runs agents in Docker-backed isolation under declarative, deny-by-default network and filesystem policy from manifests (Firecracker micro-VMs planned); beta, AGPL-3.0.

## Process & namespace sandboxes

Syscall/filesystem/network restriction for individual processes, built on Bubblewrap, Landlock, and seccomp.

- [Anthropic Sandbox Runtime](https://github.com/anthropic-experimental/sandbox-runtime) - Filesystem and network restrictions for arbitrary processes via Seatbelt on macOS and bubblewrap on Linux, plus proxy-based domain allowlisting.
- [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) - Agent runtime that enforces declarative YAML policies on file access, exfiltration and network activity (alpha).
- [Greywall](https://github.com/GreyhavenHQ/greywall) - Container-free, deny-by-default sandbox for filesystem, network and syscalls on Linux and macOS, with an allow-by-default watch mode.
- [Fence](https://github.com/fencesandbox/fence) - Lightweight, container-free sandbox that runs commands under network and filesystem restrictions.
- [Landrun](https://github.com/Zouuup/landrun) - Runs any Linux process in an unprivileged Landlock sandbox, firejail-style but kernel-native.
- [sandlock](https://github.com/multikernel/sandlock) - Confines untrusted code with Landlock, seccomp-bpf and seccomp user notification; no root, no cgroups, copy-on-write working directory.
- [HiveBox](https://github.com/TetiAI/hivebox) - Namespaces, cgroups, seccomp and Landlock behind a CLI and REST API, one OpenCode agent per sandbox.
- [Runseal](https://github.com/zambodotdev/runseal) - Runner for agent-written Python/JavaScript in Linux PID, mount and network namespaces (no network interface, read-only system dirs, env allowlist, rlimits) that signs each run into an offline-verifiable AER-1 receipt; falls back to an unisolated process where namespaces are unavailable, and runs past the first 25 need a paid licence. MVP.
- [ClaudeCage](https://github.com/PACHAKUTlQ/ClaudeCage) - Packs Claude Code into a single portable bubblewrap sandbox scoped to one project directory.
- [TartarOS](https://github.com/carlostapiacl/tartaros) - Single binary that confines a coding agent with Landlock and seccomp on Linux and Seatbelt on macOS; egress is denied by default and opened per domain through a local broker. Alpha.

## Filesystem & WebAssembly sandboxes

- [AgentFS](https://docs.turso.tech/agentfs) - Copy-on-write filesystem for agents stored in a single SQLite database; the CLI wraps an existing program in a sandboxed session.
- [LocalSandbox](https://github.com/coplane/localsandbox) - Python SDK combining just-bash, AgentFS and Pyodide into a persistent WebAssembly-backed bash/python environment (beta, unaudited).
- [Wassette](https://github.com/microsoft/wassette) - Security-oriented runtime that serves WebAssembly Components as MCP tools.
- [Eryx](https://github.com/eryx-org/eryx) - Runs untrusted CPython on Wasmtime with memory and CPU limits and no filesystem or network access by default.
- [Capsule](https://github.com/capsulerun/capsule) - Runtime that executes agent tasks as untrusted code in isolated WebAssembly environments.
- [AgentVM](https://github.com/deepclause/agentvm) - Node.js library running an Alpine Linux VM compiled to WebAssembly (container2wasm) in a worker thread.
- [amla-sandbox](https://github.com/amlalabs/amla-sandbox) - WebAssembly sandbox for agent code with capability enforcement, a virtual filesystem and no network.
- [Submilli](https://github.com/submilli/submilli-runtime) - Runtime for code-mode agents that runs agent-written programs in WebAssembly inside the server process, with memory, stack and fuel limits, no raw network connection, a per-program virtual filesystem and default-deny permissions on operations, files and argument values; early-stage (pre-1.0).

## Isolation building blocks

| Project                                                                  | Type                                    | License    |
| ------------------------------------------------------------------------ | --------------------------------------- | ---------- |
| [Firecracker](https://github.com/firecracker-microvm/firecracker)        | microVM (KVM)                           | Apache-2.0 |
| [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor) | microVM (KVM)                           | Apache-2.0 |
| [Kata Containers](https://github.com/kata-containers/kata-containers)    | microVM (OCI/CRI)                       | Apache-2.0 |
| [gVisor](https://github.com/google/gvisor)                               | user-space kernel                       | Apache-2.0 |
| [libkrun](https://github.com/containers/libkrun)                         | microVM library                         | Apache-2.0 |
| [Flintlock](https://github.com/liquidmetal-dev/flintlock)                | microVM lifecycle mgmt                  | MPL-2.0    |
| [forkd](https://github.com/deeplethe/forkd)                              | fork-from-warm µVM engine (Firecracker) | Apache-2.0 |
| [Bubblewrap](https://github.com/containers/bubblewrap)                   | process sandbox                         | LGPL-2.0   |

## Adjacent

Related but not untrusted-code sandboxes for coding agents:

- [Ona](https://ona.com) - Formerly Gitpod; container-based CDE + agent orchestration. **Acquired by OpenAI (announced June 2026, deal pending); folding into Codex.**
- [Coder](https://coder.com) - Self-hosted CDE; isolation delegated to the provisioned backend. AGPL-3.0 (+ enterprise).
- [CodeSandbox SDK](https://codesandbox.io) - microVM CDE (now part of Together AI); primarily a dev environment.
- [GitHub Codespaces](https://github.com/features/codespaces) - Cloud dev environments; see also [Replit](https://replit.com).
- [Steel.dev](https://steel.dev) - Sandboxed browser sessions (not general code exec).
- [Clusy](https://www.clusy.io) - Agent-native notebook for ML/data science; managed-only, runs agent-written cells on cloud CPU/GPU "managed cloud sandboxes". Isolation mechanism, tenant boundary and egress controls undocumented; workspace separation stated as logical only.
- [Cloudish](https://cloudish.ai) - Managed container host for agent apps: each app is its own Kubernetes pod on worker machines shared with other tenants, sandboxed with gVisor by default (`kata` per app via `runtimeClass`), so apps don't share the host kernel; inbound only through the platform proxy, no Kubernetes credentials, default seccomp and no privilege escalation; pod-to-pod traffic is not restricted yet.
- [ComputeSDK](https://computesdk.com) - Provider-agnostic router/SDK across sandbox backends (no own isolation); see also [VibeKit](https://docs.vibekit.sh).
- [agentbox (madarco)](https://github.com/madarco/agentbox) - Self-hosted CLI running coding agents in parallel (Docker+FUSE / cloud VM); dev-workflow tooling on off-the-shelf isolation. MIT.
- [Giant Swarm Agent Platform](https://www.giantswarm.io/agent-platform) - Kubernetes-based agent governance/orchestration control plane (MCP); ships no dedicated untrusted-code sandbox.
- [HOL Guard](https://hol.org/guard) - Policy checks for supported AI coding-agent shell, file, package and MCP actions; no process or VM isolation.
- [Fireactions](https://github.com/hostinger/fireactions) - GitHub-Actions runner orchestrator on Firecracker µVMs; no agent/sandbox API. Apache-2.0.
- [dtshim](https://github.com/korableg/dtshim) - Host-command bridge for agents in Docker containers: a symlinked client forwards args, env and stdin to a host daemon over TCP or a Unix socket, which runs the command on the host, optionally restricted by a YAML allowlist policy; adds no isolation itself. MIT.
- [Buddy Sandboxes](https://buddy.works/sandboxes) - Managed Linux machines in the Buddy.Works cloud, each with its own filesystem, processes and network, a persistent disk, passwordless `sudo` and Claude Code preinstalled; Git fetch and push are granted per Sandbox, so no repository credentials sit inside, and other secrets are injected as environment variables or files (encrypted at rest). Hypervisor and egress controls undocumented. Proprietary.
- [airgap](https://github.com/dhruvil-codes/airgap) - MCP server and CLI that runs agents' builds and tests in disposable GMI Cloud AgentBox or E2B microVMs (outbound open by default, optional none/allowlist policy where the backend enforces it) and redacts secrets from returned output; no own isolation layer, local Docker trial mode shares the host kernel. Early development.

## Contributing

PRs welcome — **and actually reviewed** (as time allows; no bot auto-closing your PR). See [`CONTRIBUTING.md`](CONTRIBUTING.md) and the [Code of Conduct](code-of-conduct.md). Maintained by [@fhiltscher](https://github.com/fhiltscher) ([LinkedIn](https://www.linkedin.com/in/franz-hiltscher/)).

- One project per PR. Every matrix cell needs a **source link** (official docs/repo). Don't know a value? Use `?` — never guess.
- Entries must run agent-generated code with a real isolation boundary; no dead projects, no marketing-only pages. License is not a criterion.
- Spotted stale or wrong data? Open an issue or PR — accuracy is the whole point.

Released under [CC0-1.0](LICENSE) — public domain.

[^resume]: E2B is ephemeral but supports pause/resume.
[^agentenv]: AgentENV sources: [architecture](https://kvcache-ai.github.io/AgentENV/latest/internals/architecture.html), [networking and persistence](https://kvcache-ai.github.io/AgentENV/latest/concepts/sandboxes.html), [environment injection](https://kvcache-ai.github.io/AgentENV/latest/concepts/templates.html), and [license](https://github.com/kvcache-ai/AgentENV/blob/main/LICENSE).
[^ainclave]: ainclave's own [docs](https://www.ainclave.com/security/microvm-isolation) describe a placeholder env var, live-substituted on the outbound request by a proxy — but that proxy runs inside the same guest as the agent process, and ainclave itself calls cross-process leakage to the agent "untested."
[^workpaper]: Workpaper sources: [own-kernel VM, not a container](https://docs.workpaper.co/how-it-works), [full outbound internet](https://docs.workpaper.co/limits) (the no-sign-up [free trial](https://docs.workpaper.co/free-trial) is limited to code/package sites and AI APIs), [secrets passed with `--env`](https://docs.workpaper.co/agents), and stop saves disk and memory (how-it-works page).
[^createos]: CreateOS Sandbox sources: [Firecracker microVM per sandbox](https://docs.createos.sh/Sandbox/SDK/Explanation/VM-Sandboxes), [egress open with no rules, deny-by-default once any allowlist rule is set, enforced on the host](https://docs.createos.sh/Sandbox/REST-API/Egress), [secrets passed as `envs` are readable inside the sandbox](https://docs.createos.sh/Sandbox/Security), and state: [disposable, ephemeral sandboxes](https://docs.createos.sh/Sandbox/Overview) that can also be [paused to a durable snapshot and resumed](https://docs.createos.sh/Sandbox/REST-API/Pause-Resume-Fork).
[^instabox]: InstaBox sources: [Firecracker microVM per Linux machine](https://instabox.sh/docs/machines/overview), [outbound network policy (`--allow-domain`, `--allow-cidr`, `--block-outbound`)](https://instabox.sh/docs/security/network-policy), [outbound HTTPS proxy swapping opaque `ibsec_...` placeholders so real credentials never land in the machine](https://instabox.sh/docs/security/secrets), and [persistent disk with RAM-preserving auto-pause and snapshots](https://instabox.sh/docs/machines/auto-pause).
[^getrollouts]: getrollouts sources: [Firecracker microVM per sandbox, outbound open by default, `allow_internet_access=False` and `allow_out`/`deny_out` allowlist, `envs` readable inside the sandbox](https://getrollouts.dev/docs#security), [hosted service, no self-host](https://getrollouts.dev/vs-e2b), and state: [pause keeps memory and disk, paused sandboxes kept 30 days](https://getrollouts.dev/docs#lifecycle).
[^flockvm]: flockvm sources: [Firecracker microVM under jailer, own uid, chroot, cgroup v2, and tap](https://flockvm.com/docs/security/isolation), [full outbound IPv4 internet, SMTP blocked, VM-to-host and VM-to-VM dropped by host nftables](https://flockvm.com/docs/vms/networking), [environment variables and secret files installed at first boot, with a "Safe for third parties" switch](https://flockvm.com/docs/vms/environments), and [persistent disk across stop/start plus memory-preserving pause/resume](https://flockvm.com/docs/vms/lifecycle).
[^kosa8]: kosa8 sources: [own VM and kernel per sandbox, network guard and key broker on the host](https://docs.kosa8.com/guides/how-it-works/), [Virtualization.framework on macOS, Cloud Hypervisor on Linux](https://docs.kosa8.com/guides/developers/), [`any` / `deny` / allow-list egress, enforced on the host](https://docs.kosa8.com/guides/network/), [brokered keys: the sandbox holds a placeholder](https://docs.kosa8.com/guides/credentials/) (on kosa8 Cloud: [Secrets](https://docs.kosa8.com/guides/cloud-secrets/)), self-host by [installing it](https://docs.kosa8.com/guides/install/) or managed on [kosa8 Cloud](https://docs.kosa8.com/guides/cloud/), state: [a stopped sandbox keeps its disk](https://docs.kosa8.com/guides/first-sandbox/) and [`--ephemeral` deletes it on stop](https://docs.kosa8.com/reference/sandbox-create/), and license: [proprietary](https://kosa8.com/terms/). Isolation: `kosa8 sandbox` and `kosa8 agent run` get a VM of their own, while `kosa8 run` and the Docker-compatible API share one VM, with containers in it separated by ordinary container isolation (how-it-works page). Egress: the default depends on the entry point (network page, "Defaults"): `any` for `kosa8 sandbox create`, `deny` for the MCP `sandbox_create` tool, closed except through the broker for the built-in `claude`, `codex`, `gemini` and `opencode` kits (`copilot` has an address allow-list, `shell` no network), and an organisation's signed `default_egress` overrides the first two. Secrets: the `copilot` kit still passes `GITHUB_TOKEN` into the sandbox (credentials page), because the Copilot CLI cannot be pointed at the broker.
[^briq]: briq sources: [Firecracker microVM isolation and open egress](https://briq.cloud/docs/security), which also describes the credential gateway; gateway-based brokering is opt-in with `hosts` or team scope, while `{ secret, value }` without those options is injected into the environment and readable by code ([secrets docs](https://briq.cloud/docs/concepts/secrets)). The secrets docs also state that briq does not yet have an egress allow-list. Sleep preserves the disk and memory snapshot ([lifecycle docs](https://briq.cloud/docs/concepts/lifecycle-and-sleep#sleep)). The [managed service](https://briq.cloud/docs/getting-started) does not state a license; briqyard's [runtime repository is AGPL-3.0](https://github.com/briq-cloud/briqyard/blob/main/LICENSE).
[^tuist]: Tuist Sandboxes sources: [each sandbox is its own virtual machine, and a sandbox can reach the internet](https://tuist.dev/en/docs/guides/features/sandboxes#security); Linux sandboxes are [Firecracker microVMs run by sandboxd](https://github.com/tuist/tuist/blob/main/infra/sandboxd/AGENTS.md), which lists per-account egress allowlists as [not built yet](https://github.com/tuist/tuist/blob/main/infra/sandboxd/AGENTS.md#not-yet); macOS sandboxes [run on Apple silicon with Xcode](https://tuist.dev/en/docs/guides/features/sandboxes#platforms) as [Tart VMs](https://github.com/tuist/tuist/blob/main/infra/linux-vm-foundations.md); secrets are passed in with [`--env`](https://tuist.dev/en/docs/guides/features/sandboxes#cli-exec), while the build cache uses a [short-lived token minted per command](https://tuist.dev/en/docs/guides/features/sandboxes#tuist-in-sandbox); [paused and archived sandboxes keep their disk](https://tuist.dev/en/docs/guides/features/sandboxes#pricing); [MIT, with the server under MPL-2.0](https://github.com/tuist/tuist/blob/main/LICENSE.md).

[^hotcell]: Hotcell runs Docker containers by default (`HOTCELL_DRIVER=container`); Firecracker (Linux/KVM) and Apple Virtualization (macOS) microVMs are opt-in, selectable per sandbox ([reference](https://github.com/directionally-local/hotcell/blob/main/docs/reference.md)). Egress: default-deny is opt-in on the default install (`HOTCELL_EGRESS_ENFORCE`, default `false`), kernel-enforced on Linux and advisory on macOS Docker Desktop. MicroVM guests without a NIC can only reach out through the host-side gateway over vsock; with `networked: true` (Firecracker only) egress is advisory ([egress docs](https://github.com/directionally-local/hotcell/blob/main/docs/egress.md)). Secrets: the gateway swaps a per-sandbox token for the real key on the way out (same page). State: the `/workspace` volume survives stop/start and daemon restarts; `hotcell run` is a one-shot create → run → destroy ([guide](https://github.com/directionally-local/hotcell/blob/main/docs/guide.md)). [License](https://github.com/directionally-local/hotcell/blob/main/LICENSE): Apache-2.0.

[^boxfork]: boxfork sources: [gVisor (`runsc`) isolation, plain containers if gVisor is not installed](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md#boundary-1-a-sandbox-and-the-host-kernel), [gaps: a sandbox with a network can connect to each address on the internet, and the daemon has no list of permitted addresses; the environment variables of a sandbox are in the configuration of its container](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md#what-is-not-protected), [`--no-network` turns networking off for a sandbox; `--env NAME=value` sets environment variables](https://github.com/mvplab-ai/boxfork/blob/main/docs/reference/cli.md), [self-hosted: one binary on a Linux machine](https://github.com/mvplab-ai/boxfork#why-boxfork), [volumes keep data after a sandbox goes](https://github.com/mvplab-ai/boxfork/blob/main/docs/security.md#boundary-6-volumes-and-the-model-cache), and [Apache-2.0 license](https://github.com/mvplab-ai/boxfork/blob/main/LICENSE).

[^cubepod]: CubePod sources: [Kata Containers MicroVM isolation with dedicated guest Linux kernel and dual persistent CSI raw block PVCs](https://github.com/cubeplexai/cubepod#cube-pod-vs-upstream-e2b--standard-sandboxes) ([architecture](https://github.com/cubeplexai/cubepod/blob/main/docs/architecture.md)), [configurable allow/deny egress rules (`NetworkPolicySpec`)](https://github.com/cubeplexai/cubepod/blob/main/api/v1alpha1/types.go), [brokered secrets (`cpodref_` placeholders intercepted via `nftables` by an in-pod egress sidecar and exchanged with the control-plane vault over per-sandbox mTLS)](https://github.com/cubeplexai/cubepod#5-built-in-zero-trust-egress--secret-vault) — the substituting sidecar runs as a separate container inside the same Kata guest VM, and brokering requires the egress sidecar (`egress.enabled`, off by default), and [Apache-2.0 license](https://github.com/cubeplexai/cubepod/blob/main/LICENSE).

[^stratabox]: StrataBox sources: `CreateSandboxRequest` defaults to `Container` ([sandbox.rs#L226](https://github.com/stratabox/stratabox/blob/main/crates/stratabox-proto/src/models/sandbox.rs#L226)), with opt-in Firecracker microVM and QEMU/KVM full VM backends ([architecture](https://github.com/stratabox/stratabox/blob/main/docs/architecture.md#L20-L22); [SECURITY.md](https://github.com/stratabox/stratabox/blob/main/SECURITY.md#L23) specifies `MicroVm` or `FullVm` for hostile/untrusted workloads); default-deny egress with allowlists enforced via cgroup v2 eBPF LPM-miss → deny ([ebpf/prog/mod.rs#L104-L110](https://github.com/stratabox/stratabox/blob/main/crates/stratabox-sandbox/src/network/ebpf/prog/mod.rs#L104-L110)) and per-TAP host nftables ([nftables.rs#L165-L198](https://github.com/stratabox/stratabox/blob/main/crates/stratabox-sandbox/src/network/nftables.rs#L165-L198)); env vars injected via [`CreateSandboxRequest.env`](https://github.com/stratabox/stratabox/blob/main/crates/stratabox-proto/src/models/sandbox.rs#L200); [ephemeral `FnCall` and persistent pause/resume/snapshot/fork state](https://github.com/stratabox/stratabox/blob/main/docs/architecture.md#L231-L237); and [dual MIT / Apache-2.0 license](https://github.com/stratabox/stratabox/blob/main/Cargo.toml#L17).

[^peerfoundry]: PeerFoundry sources: [llms.txt](https://run.peerfoundry.ai/llms.txt) — the container lives for 45000 ms (45 seconds) (kernel not specified), no outbound network, the API and MCP server live at run.peerfoundry.ai (no self-host option documented), and files in `/workspace` stay for 7 days, 20 MB at most (the container itself ends after each run); the [run request](https://run.peerfoundry.ai/openapi.json) has no network or egress field; secrets: `?` (not documented); license: hosted service, no open-source license stated, [SDK MIT](https://github.com/peerfoundry-ai/run-workspace/blob/main/LICENSE).

[^browserpod]: BrowserPod sources: [WebAssembly Linux kernel running in the browser](https://browserpod.io/docs/overview); [the fetch network follows the browser's CORS rules by default, and Edge Pro lets you edit the allowlist per API key](https://browserpod.io/docs/understanding-browserpod/networking); [ephemeral by default, persistent with a `storageKey`](https://browserpod.io/docs/understanding-browserpod/filesystem); [Community Licence, with self-hosting and redistribution needing an Enterprise Licence](https://browserpod.io/docs/more/licensing).

[^sprites]: Sprites sources: [outbound is unrestricted by default; a DNS-based allowlist policy is opt-in and set from outside the Sprite](https://docs.fly.io/sprites/concepts/networking); [connectors keep the credential in the organization and the Sprites gateway attaches it, "The Sprite never holds the provider token"](https://docs.fly.io/sprites/concepts/connectors) (opt-in; pasting a token into the environment also works). Corrected per [#61](https://github.com/fhiltscher/awesome-ai-coding-sandboxes/issues/61).

[^virtax]: virtax sources: [each machine is a KVM virtual machine with its own kernel](https://docs.virtax.dev), on [its own VMM in Rust](https://github.com/boxd-sh/virtax#the-four-primitives); [egress rules per net device: everything (the default), nothing, or an ordered allow/deny list](https://docs.virtax.dev/concepts/networks#egress-rules); [secrets from a write-only store are put inside the machine as environment variables or files](https://docs.virtax.dev/build/secrets); [disks outlive the machine](https://docs.virtax.dev/concepts/disks), and [hibernate keeps its memory](https://docs.virtax.dev/build/hibernate). License: [source-available core (PolyForm Noncommercial with a small-company exception), Apache-2.0 SDKs, CLI and API](https://github.com/boxd-sh/virtax#license). Not related to virtx, which is a different project.
