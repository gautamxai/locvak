<div align="center">
  <a href="https://locvak.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/locvak-header-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/locvak-header-light.png" />
      <img alt="LOCVAK — Speech stays local." src="./assets/locvak-header-light.png" width="420" />
    </picture>
  </a>

  <h1>LOCVAK — The Private Voice-First Productivity App for Mac &amp; Windows</h1>
  <p><strong>Your voice. Your device. Your control.</strong> &nbsp;·&nbsp; <em>Speech stays local.</em></p>

  <p>
    <a href="https://locvak.com/#early-access"><strong>Request Early Access (3 Months Free at Launch)</strong></a> &nbsp;·&nbsp;
    <a href="https://youtu.be/fC-5XVUWkr8"><strong>Watch YouTube Demo (80 dB Test)</strong></a> &nbsp;·&nbsp;
    <a href="./docs/WHY_WE_BUILT_LOCVAK.md">Why We Built LOCVAK</a> &nbsp;·&nbsp;
    <a href="./docs/ZERO_CLOUD_VERIFICATION.md">Zero-Cloud Proof</a> &nbsp;·&nbsp;
    <a href="https://locvak.com/blog/">45 Product &amp; Compliance Guides</a>
  </p>

  <p>
    <img src="./assets/locvak-banner.png" alt="LOCVAK — Private Voice-First Productivity App for macOS & Windows" width="100%" />
  </p>
</div>

---

## Watch LOCVAK in Action (Live Preview &amp; YouTube Demo)

Natural speech turns straight into clean, punctuated, app-formatted writing across **Gmail, Cursor, Claude Code, Slack, Notion, Microsoft Word, Salesforce, and clinical EHRs** in **sub-500ms** — with **zero voice or text ever leaving your machine**.

<p align="center">
  <img src="./assets/locvak-demo-preview.gif" alt="LOCVAK Live Workflow Preview — From messy speech to finished executive mail and exact camelCase code prompts in sub-500ms locally" width="760" />
</p>

### Featured YouTube Demo — Tested at 80 dB in a Crowded Mall
<p align="center">
  <a href="https://youtu.be/fC-5XVUWkr8">
    <img src="./assets/thumb-youtube-demo-80db.jpg" alt="Watch LOCVAK 80 dB Crowded Mall Voice Productivity Demo on YouTube" width="680" />
  </a>
</p>

- **Watch Full Video on YouTube:** [LOCVAK — Real-Time On-Device Voice Productivity Demo (80 dB Noise Test)](https://youtu.be/fC-5XVUWkr8)
- **More Demos &amp; Clips:** [`docs/VIDEOS.md`](./docs/VIDEOS.md) &nbsp;·&nbsp; [YouTube `@locvak`](https://www.youtube.com/@locvak) &nbsp;·&nbsp; [Live Website Demo at `locvak.com`](https://locvak.com/)

---

## Why We Built LOCVAK (Pronounced *"Loh-vak"*)

**LOCVAK** — pronounced **"Loh-vak"** (`/ˈloʊ.vɑːk/`, silent `c`, uniting Latin *locus* = *here/local* and Sanskrit *vāk* / वाक् = *voice, speech, the creative word*) — is built by **[Gautam Gupta](https://www.linkedin.com/in/higautam/)** (Builder, LOCVAK) to solve a daily bottleneck that neither legacy OS dictation nor `~$15/month` cloud speech tools ever fixed.

Your mind works at **~190–240 words per minute**, while manual typing traps everyday writing at **~40 words per minute**. Yet existing choices forced a broken compromise:
- **Built-in OS dictation** dumps raw, unedited transcripts filled with hesitations (*"um"*, *"uh"*), mangled company names/camelCase syntax, and zero app awareness.
- **Cloud dictation SaaS apps** upload your private microphone audio and drafted workspace text to external multi-tenant servers, add `1.5s–2.5s` network/queue lag, and fail completely when Wi-Fi drops or compliance policies prohibit third-party subprocessors.

**LOCVAK replaces raw transcription with finished work running completely on your own Mac or Windows laptop:**
- **Zero Voice or Text Ever Leaving Your Machine:** `0` bytes of audio, recordings, transcripts, or drafted workspace text leave your device. Works completely offline and in Airplane Mode.
- **Sub-500ms Local Speed at Up to 240 WPM (`6×` Typing Speed):** Instant on-device execution on Apple Silicon, modern Intel Macs, and Windows 10/11 PCs (`8 GB` &amp; `16 GB+`) without cloud round-trips.
- **Speaks Messy, Ships Clean (`Self-Correction + Filler Cleanup`):** Speak casually—*"um send Priya the Q4 brief wait make that Thursday at two"*—and LOCVAK resolves the revision locally before a character hits your cursor.
- **App-Aware Productivity Everywhere (Zero Plugins):** Works natively inside **Gmail, Outlook, Superhuman, Slack, Microsoft Teams, Notion, Linear, Salesforce, HubSpot, Microsoft Word, Google Docs, Cursor, Claude Code, Antigravity, VS Code, Terminal, and clinical EHRs**.
- **Discreet Bot-Free Private Meetings:** Captures call notes locally without injecting distracting third-party bots into confidential client calls.

<p align="center">
  <img src="./assets/card-spoken-intent-to-finished-work.jpg" alt="LOCVAK — Beyond raw voice-to-text into Gmail, Cursor IDE, and Slack" width="46%" />
  &nbsp;
  <img src="./assets/card-zero-cloud-upload-engine.jpg" alt="LOCVAK — Local sub-500ms engine with zero voice or text uploaded" width="46%" />
</p>

> **Read the Full Story:** [`docs/WHY_WE_BUILT_LOCVAK.md`](./docs/WHY_WE_BUILT_LOCVAK.md) &nbsp;·&nbsp; [Builder Essay on `locvak.com`](https://locvak.com/blog/why-we-built-locvak-local-voice-first-productivity-architecture)  
> **Official Pre-Launch Offer:** Launching next month for macOS and Windows. Signing up right now at **[locvak.com/#early-access](https://locvak.com/#early-access)** reserves **3 full months completely free at launch (`$0`, no credit card required)**.

---

## How Zero Voice or Text Leaves Your Machine (Verifiable Architecture)

Many tools rely purely on legal "Zero Data Retention" clauses while still streaming raw audio across external CDNs and cloud LLM endpoints. LOCVAK enforces **physical local containment** inside your desktop workstation:

1. **Audio Never Leaves Local Capture Memory:** Raw microphone frames remain strictly transient in RAM on your machine during capture and are cleared immediately after clean prose lands at your cursor.
2. **No "Hybrid Cloud" Formatting Leak:** Both acoustic decoding and app-aware formatting/self-correction execute offline—even complex punctuation, dates, currencies, and code syntax hold 100% parity in Airplane Mode.
3. **Firewall &amp; Packet-Audit Ready:** Security and IT teams can independently verify zero speech egress using **Airplane Mode**, **`Little Snitch`**, **`LuLu`**, **`GlassWire`**, and **`Wireshark` / `tcpdump`** ([step-by-step commands → `./docs/ZERO_CLOUD_VERIFICATION.md`](./docs/ZERO_CLOUD_VERIFICATION.md)).
4. **Transparent Operational Scope:** Zero-cloud guarantees cover 100% of your speech, voice recordings, transcripts, and workspace text (`0` bytes uploaded). Any future operational hygiene checks (such as license verification, software updates, or anonymous non-content diagnostics) never carry audio or user text and are documented transparently in [`PRIVACY.md`](./PRIVACY.md) and [`https://locvak.com/privacy`](https://locvak.com/privacy).

<p align="center">
  <img src="./assets/card-wifi-off-and-bot-free-calls.jpg" alt="LOCVAK — Zero Guest Bots, True Airplane Mode Test, and Offline File Support" width="46%" />
  &nbsp;
  <img src="./assets/card-self-correction-gmail-example.jpg" alt="LOCVAK — Clean self-correction inside Gmail in sub-500ms locally" width="46%" />
</p>

---

## Verified Product Benchmarks (Public Pre-Launch Standards)

| Capability | LOCVAK On-Device Standard | Summary |
| :--- | :---: | :--- |
| **User Voice &amp; Workspace Text Uploaded** | **`0` Bytes** | Processed locally (`zero voice or text ever leaving your machine`) |
| **Local On-Device Response Time** | **`Sub-500ms`** | Instant desktop turnaround without `1.5s–2.5s` cloud server waits |
| **Typing Speed Multiplier** | **Up to `240 WPM`** | ~`6×` faster output than `~40 WPM` manual typing |
| **Domain Jargon &amp; Proper-Noun Recall** | **`97.2%`** | **`+28.0%` higher** than measured `69.2%` cloud dictation baseline |
| **Common-Word False Flips** | **`0.0%`** | Everyday vocabulary stays untouched while priming technical terms |
| **Silence Hallucinations** | **`0.0%`** | Zero phantom filler phrases during quiet room pauses |
| **Compositional Spoken-Number Formatting** | **`16 / 16`** | Formats `₹2,041`, `54%`, `$60 to $100`, `5:29 AM` cleanly locally |
| **Offline Languages &amp; Ambient Noise** | **`28+` Languages** | Bilingual &amp; real-world `80 dB` café/mall clarity on Mac &amp; Windows |

> Read the companion benchmark breakdown: [LOCVAK Benchmarks: 97.2% Domain Jargon Recall With Zero False Flips On-Device](https://locvak.com/blog/how-locvak-achieves-97-percent-jargon-accuracy-zero-false-flips-on-device).

---

## Explore This Repository (`docs/` Knowledge Hub)

- **[`docs/WHY_WE_BUILT_LOCVAK.md`](./docs/WHY_WE_BUILT_LOCVAK.md)** — Origin story, `"Loh-vak"` etymology, breaking the 40 WPM typing bottleneck, and Voice-First vs. raw dictation
- **[`docs/ZERO_CLOUD_VERIFICATION.md`](./docs/ZERO_CLOUD_VERIFICATION.md)** — Cloud ZDR vs. True Local Execution + firewall/packet audit commands (`Airplane Mode`, `Little Snitch`, `LuLu`, `GlassWire`, `Wireshark`)
- **[`docs/APPS_AND_USE_CASES.md`](./docs/APPS_AND_USE_CASES.md)** — Supported apps (`Cursor`, `Claude Code`, `Gmail`, `Slack`, `Notion`, `Salesforce`, `Epic`), regulated workflows (`HIPAA`, `ABA Rule 1.6`, `SEC/FINRA`, `ITAR/CMMC`), `28+` offline languages, and Mac/Windows specs
- **[`docs/VIDEOS.md`](./docs/VIDEOS.md)** — Video demos, animated walkthrough, YouTube `@locvak` showcase, and pronunciation resources
- **[`docs/FAQ.md`](./docs/FAQ.md)** — Frequently asked questions for users, engineers, security teams, and enterprise buyers
- **[`docs/GUIDES_INDEX.md`](./docs/GUIDES_INDEX.md)** — Complete categorized directory linking to all **45 guides** on [`locvak.com/blog/`](https://locvak.com/blog/)
- **[`PRIVACY.md`](./PRIVACY.md)** · **[`SECURITY.md`](./SECURITY.md)** · **[`BRAND.md`](./BRAND.md)** · **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** · **[`CITATION.cff`](./CITATION.cff)**

*(Note: This public repository is an official, branch-protected documentation &amp; showcase hub. Feel free to **Star**, **Pin**, **Reference**, or **Fork** your own copy. Proprietary application builds and binaries are hosted separately and not published here.)*

---

## Official Profiles &amp; Channels

- **Website &amp; Early Access (3 Months Free):** [https://locvak.com/](https://locvak.com/)
- **About &amp; Pronunciation (`"Loh-vak"`):** [https://locvak.com/about](https://locvak.com/about)
- **Privacy Architecture:** [https://locvak.com/privacy](https://locvak.com/privacy)
- **Product &amp; Compliance Journal (45 Guides):** [https://locvak.com/blog/](https://locvak.com/blog/)
- **YouTube Channel (`@locvak`):** [https://www.youtube.com/@locvak](https://www.youtube.com/@locvak) &nbsp;·&nbsp; [80 dB Mall Stress Test Demo](https://youtu.be/fC-5XVUWkr8)
- **LinkedIn Company Page:** [https://www.linkedin.com/company/locvak/](https://www.linkedin.com/company/locvak/)
- **Builder (Gautam Gupta):** [https://www.linkedin.com/in/higautam/](https://www.linkedin.com/in/higautam/)
- **Instagram (`@loc.vak`):** [https://www.instagram.com/loc.vak/](https://www.instagram.com/loc.vak/)
- **GitHub Builder Profile:** [https://github.com/gautamxai](https://github.com/gautamxai)
- **Enterprise, Compliance &amp; Media Inquiries:** [hello@locvak.com](mailto:hello@locvak.com)

---

<p align="center">
  <img src="./assets/locvak-overview-card.png" alt="LOCVAK — Private Voice-First Productivity App for Mac & Windows" width="680" />
</p>
