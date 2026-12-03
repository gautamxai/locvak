<div align="center">
  <h1>LOCVAK — Frequently Asked Questions</h1>
  <p>Clear answers for developers, security teams, clinicians, attorneys, executives, and evaluators on macOS and Windows.</p>
</div>

---

## Brand, Pronunciation & Availability

**1. What is LOCVAK and how is LOCVAK pronounced?**  
**LOCVAK** is pronounced **"Loh-vak"** (`/ˈloʊ.vɑːk/`, with a silent **`c`**). The name unites Latin *locus* (*here / local*) and Sanskrit *vāk* (वाक् — *voice, speech, the creative word*). LOCVAK is the private **voice-first productivity app for macOS and Windows**—and has no relation to physical hardware locks. Hear the pronunciation on [`locvak.com/about`](https://locvak.com/about).

**2. When does LOCVAK launch and what is the Early Access offer?**  
LOCVAK launches next month for macOS and Windows (`8 GB` and `16 GB+` hardware). Signing up right now at **[https://locvak.com/#early-access](https://locvak.com/#early-access)** reserves **3 full months completely free at launch (`$0`, no credit card required)**.

**3. Is LOCVAK only for Mac or does it run on Windows too?**  
Both! LOCVAK runs natively on **macOS** (Apple Silicon & modern Intel) and **Windows 10/11 (64-bit)** across everyday `8 GB` and `16 GB+` laptops and workstations.

---

## Privacy & Zero-Cloud Architecture

**4. Does any microphone audio, speech, or typed/dictated text leave my computer?**  
No. **Zero bytes** of voice audio, speech recordings, transcripts, or drafted workspace text ever leave your machine. All capture, recognition, disfluency cleanup, self-correction, and formatting run locally on your device.

**5. Does LOCVAK work completely offline or in Airplane Mode?**  
Yes. Turn off Wi-Fi or unplug Ethernet completely—LOCVAK keeps converting natural speech into formatted, ready-to-send writing at full **sub-500ms** local speed without degrading punctuation or domain jargon.

**6. How does LOCVAK handle license checks, updates, and operational transparency?**  
Unlike ambiguous marketing pledges, LOCVAK transparently distinguishes **user speech/workspace text** (`0` bytes ever uploaded) from standard software hygiene checks (license verification, app updates, non-content operational diagnostics). Those operational checks never contain user audio, transcripts, or text, as detailed in [`PRIVACY.md`](../PRIVACY.md) and [`https://locvak.com/privacy`](https://locvak.com/privacy).

**7. Can our IT or InfoSec team independently verify zero speech egress?**  
Yes. Follow the 3-minute network verification steps in [`docs/ZERO_CLOUD_VERIFICATION.md`](./ZERO_CLOUD_VERIFICATION.md) using **Airplane Mode**, **`Little Snitch`**, **`LuLu`**, **`GlassWire`**, or **`Wireshark` / `tcpdump`**.

---

## Voice-First Productivity & Performance

**8. Why is LOCVAK a "voice-first productivity app" instead of basic voice-to-text?**  
Basic dictation dumps literal, messy words filled with *"um"* / *"uh"*, unfixed mid-sentence restarts, and lowercase errors—forcing you to manually edit afterward. LOCVAK understands your active app context and handles filler removal, mid-sentence self-corrections (*"Book Tuesday — actually make that Thursday before noon"*), technical syntax, spoken currency/ranges, and app-specific tone natively on-device.

**9. Which apps work with LOCVAK?**  
LOCVAK works wherever your cursor lives—no browser plugins or copy-pasting needed—including **Gmail, Outlook, Apple Mail, Superhuman, Slack, Microsoft Teams, Notion, Linear, Jira, Salesforce, HubSpot, Microsoft Word, Google Docs, Cursor, Claude Code, Antigravity, VS Code, Terminal, Epic, Athenahealth, and SimplePractice**. See [`docs/APPS_AND_USE_CASES.md`](./APPS_AND_USE_CASES.md).

**10. How fast and accurate is LOCVAK in real-world noise?**  
- **Latency:** `Sub-500ms` local response time (eliminating `1.5s–2.5s` cloud server stalls)
- **Output Velocity:** Up to **`240 WPM`** (`~6×` faster than `~40 WPM` typing)
- **Jargon & Entity Recall:** **`97.2%`** precision vs measured `69.2%` cloud baseline (`0.0%` common-word false flips)
- **Quiet & Loud Desks:** **`0.0%` silence hallucinations** and stable **`80 dB` café/mall clarity** across **`28+` offline languages**.

**11. Does LOCVAK send an annoying meeting bot into Zoom, Google Meet, or Teams calls?**  
No. LOCVAK captures discreet local call notes directly on your device—no external participant or recording bot ever joins your call.

---

## Repository Access & Permissions

**12. Why can I Star, Pin, and Fork this repo, but not directly edit files on GitHub?**  
This repository is an official, public read-only documentation & brand showcase with branch protection enabled on `main` (`0` external collaborators, Wikis & Projects disabled). You are welcome to **Star**, **Pin**, **Reference**, **Cite** ([`CITATION.cff`](../CITATION.cff)), or **Fork** your own copy. For enterprise reviews or questions, reach us at [hello@locvak.com](mailto:hello@locvak.com).
