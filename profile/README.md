## Welcome, Bromigo

**One network. Every world.** We are on a mission to build a Multimedia Interactive Franchise — community tools, memory-aware AI, games, and fiction that all connect back to one universe. Everything is built in public: the roadmaps below are live, subject to change at any time, and updated right here.

**⌁ Command hub:** [bromigos.org](https://bromigos.org) · **⌁ bromigOS:** [the desktop](https://bromigos.org/os) · **⌁ Discord:** [join the network](https://discord.gg/8bjGcFvGZU) · **⌁ BRODEC:** [brodec.ai](https://brodec.ai) · **⌁ Code:** [bromigOS](https://github.com/bromigos-org/bromigOS) · [VECTOR](https://github.com/bromigos-org/vector) · [extensions](https://github.com/bromigos-org/extensions) · [ECHOMANCER](https://github.com/bromigos-org/echomancer)

### Active operations

| Operation | Role | Status |
|---|---|---|
| [bromigOS](https://bromigos.org/os) | A desktop based on Arch Linux and Hyprland: living worlds behind your windows, holograms, your homelab on screen, and VECTOR, an AI with a voice who lives on your desk. Version 0.1.5, with a [download](https://bromigos.org/download) for the desktop and the Field Kit, plus bromigOS Server for headless machines ([source](https://github.com/bromigos-org/bromigOS)) | 🟡 EARLY ACCESS |
| [VECTOR](https://github.com/bromigos-org/vector) | The AI with a voice on the bromigOS desktop: he sees your machine and your lab, and acts within limits enforced in code | 🟡 EARLY ACCESS |
| [extensions](https://github.com/bromigos-org/extensions) | The bromigOS extensions catalog: themes, widgets and more, installed with `bromigos ext` | 🟢 ACTIVE |
| [BRODEC](https://brodec.ai) | The end-to-end encrypted messenger, with VECTOR built in and control of your lab from your phone and watch. FIELD OPS, the game (AI specialists, squad calls, geofenced missions), is inside it | 🟡 TESTING |
| [bromigos.org](https://bromigos.org) | The network's home: the worlds, the lore and its star map, the operators, and the Clearance ladder | 🟢 LIVE |
| [PC-Principal](https://github.com/bromigos-org/PC-Principal) | The Bromigos Discord agent — memory-aware conversations, moderation helpers, event capture | 🟢 LIVE |
| [ECHOMANCER](https://github.com/bromigos-org/echomancer) | Self-hosted long-term memory for AI agents: a scoped HTTP and MCP API over a Neo4j graph and vector store, with its benchmarks in [echomancer-bench](https://github.com/bromigos-org/echomancer-bench) | 🟢 ACTIVE |
| homelab | Infrastructure — local cluster, GitOps, and the memory stack the agents run on | 🟢 ACTIVE |
| echocraft.net | The Bromigos Minecraft network | 🟡 STAGING |
| [GhostWriter](https://github.com/bromigos-org/GhostWriter) | Unified messaging automation across platforms | ⏸️ ON HOLD |
| `[REDACTED]` | Horror game · RPG · living stories with custom music | 🔒 CLASSIFIED |

### Mission phases

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Bromigos MF Roadmap

    section Phase 00 — Foundation
    Bromigo Go Discord bot & features   :done, p0a, 2024-02-01, 120d
    Server onboarding & rituals         :done, p0b, after p0a, 90d
    Homelab cluster & GitOps            :done, p0c, 2024-06-01, 180d

    section Phase 01 — Intelligence
    Memory core (now ECHOMANCER)        :done, p1a, 2025-01-01, 270d
    PC-Principal memory integration     :done, p1b, after p1a, 90d
    BRODEC v1 — codec, comms, field ops :done, p1c, 2025-06-01, 365d
    SurrealDB backend pilot             :done, p1d, 2026-05-01, 90d
    Character & persona systems         :active, p1e, 2026-06-01, 150d
    bromigOS & VECTOR (early access)    :active, p1g, 2026-10-01, 90d
    Generative interaction (agents)     :active, p1f, 2026-11-01, 120d

    section Phase 02 — Worldbuilding
    Short stories & lore expansion      :active, p2a, 2026-08-01, 120d
    Coding cohort rework                :p2b, 2026-10-01, 60d
    Game nights & hackathons            :p2c, after p2b, 90d
    EchoCraft Minecraft launch          :p2d, 2027-01-01, 60d
    AI character in Minecraft           :p2e, after p2d, 60d
    Virtual novel with custom music     :p2f, 2027-02-01, 90d
    Horror game                         :p2g, after p2f, 120d
    RPG development                     :p2h, after p2g, 180d

    section Phase 03 — Broadcast
    YouTube & Twitch launch             :p3a, 2027-06-01, 90d
    Community forum                     :p3b, after p3a, 60d
    Patreon launch                      :p3c, after p3a, 60d
    Light novel manga                   :p3d, 2027-08-01, 90d
    Propaganda magazine                 :p3e, after p3d, 30d
    Merch store launch                  :p3f, after p3e, 60d
```

#### Phase 00 — Foundation ✅ COMPLETE

The community and technical base everything else stands on.

- [x] Bromigo Go Discord bot — TempChannels, VentAnonymously, PostToChannel, DeletePost, ReactionRole
- [x] Server onboarding, custom emojis, and community rituals
- [x] Homelab cluster, GitOps applications, and shared infrastructure

#### Phase 01 — Intelligence 🟡 IN PROGRESS

Memory, context, and generative interaction across the network.

- [x] The memory core, now [ECHOMANCER](https://github.com/bromigos-org/echomancer): a tenant-scoped memory service over a Neo4j graph/vector store
- [x] PC-Principal rebuilt as a memory-aware agent talking to the memory core over HTTP
- [x] BRODEC v1 — codec calls with lip-synced AI specialists, squad voice/video, live transcripts, geofenced field missions, and the HQ web command center
- [x] SurrealDB pilot — measured against Neo4j as the memory backend; Neo4j stays
- [x] bromigOS in early access — living worlds and themes, holograms, a homelab console, a Settings app, and VECTOR (October 2026); 0.1.5 adds the installer ISO, the Field Kit and bromigOS Server (November 2026)
- [x] BRODEC becomes the end-to-end encrypted messenger, with VECTOR built in and the game inside (October 2026)
- [ ] Character baselines, persona systems, and conversation research
- [ ] Generative AI features surfaced across the bot and games
- [ ] Coding agents that pick up work across the org's repos and report through VECTOR (running internally since November 2026)

#### Phase 02 — Worldbuilding 🔜 QUEUED

Stories, games, and an evolving shared canon.

- [ ] Short stories #1 and #2, lore baseline expansion, and the five expanded characters
- [ ] Reworked coding cohort and introduction course
- [ ] Community game nights and hackathon events
- [ ] EchoCraft Minecraft server launch — with an AI character from the canon walking the server
- [ ] Virtual novel with custom music
- [ ] Horror game, then the RPG

#### Phase 03 — Broadcast 📡 LONG RANGE

A home for the fandom.

- [ ] YouTube and Twitch channel launches
- [ ] Community forum on bromigos.org
- [ ] Patreon, light novel manga, propaganda magazine, and the merch store

---

*The making is part of the story. Watch the pieces arrive — or bring something to the table: [contact@bromigos.org](mailto:contact@bromigos.org)*
