<div align="center">
  <a href="https://locvak.com/about">
    <img src="../assets/locvak-header-light.png" alt="LOCVAK — Speech stays local." width="340" />
  </a>
  <h1>Why We Built LOCVAK</h1>
  <p><em>Engineering a Private Voice-First Productivity App Without Sending Voice or Text to the Cloud</em></p>
</div>

---

## Name, Etymology & Pronunciation (`"Loh-vak"`)

**LOCVAK** is always pronounced **"Loh-vak"** (`/ˈloʊ.vɑːk/`, with a silent **`c`**):

- **`LOC`** — from Latin *locus* (*here, local, on your machine*)
- **`VAK`** — from Sanskrit *vāk* (वाक् — *voice, speech, the creative word*)

> Your voice. Processed locally. Going nowhere.

Read the full origin note on [`locvak.com/about`](https://locvak.com/about) and Builder Gautam Gupta's full essay at [`locvak.com/blog/why-we-built-locvak-local-voice-first-productivity-architecture`](https://locvak.com/blog/why-we-built-locvak-local-voice-first-productivity-architecture).

---

## The Problem: 240 WPM Minds Trapped Behind 40 WPM Keyboards

Every knowledge worker hits the same daily bottleneck: natural human speech flows at conversational speed (**190–240 words per minute**), while manual keyboard typing traps emails, engineering prompts, client updates, and clinical notes around **~40 words per minute**.

When we started building **LOCVAK**, software offered users two flawed choices:

1. **Built-In OS Dictation:** Drops literal, messy, unformatted words full of hesitations (*"um"*, *"uh"*), garbles team names and technical syntax, and leaves you editing every line manually.
2. **Cloud Voice SaaS Tools (`~$15/month`):** Stream private microphone audio across external networks to third-party servers, introduce `1.5s–2.5s` round-trip stalls, die in Airplane Mode or poor Wi-Fi, and expose sensitive workplace speech under enterprise "Zero Data Retention" contracts that still transmit audio off your endpoint.

Neither trade-off made engineering sense on modern desktop laptops. Everyday **8 GB and 16 GB+ Macs and Windows PCs** can deliver fast speech recognition and clean structured formatting strictly on-device.

---

## Why Voice-First Productivity Means Finished Work — Not Raw Transcripts

Anyone who has tested simple dictation quickly realizes that raw word accuracy alone does not save hours. Spoken human thought is non-linear: you pause to think, revise a commitment mid-sentence, mix languages or technical identifiers, and switch context constantly between inbox triage, Slack updates, and IDE code prompts.

<p align="center">
  <img src="../assets/card-spoken-intent-to-finished-work.jpg" alt="LOCVAK — Voice-to-text drops raw words vs. LOCVAK app-formatted finished work" width="46%" />
  &nbsp;
  <img src="../assets/card-self-correction-gmail-example.jpg" alt="LOCVAK — Real-time mid-sentence self-correction inside Gmail in sub-500ms" width="46%" />
</p>

Inside **LOCVAK**, speech serves as the zero-friction input layer into finished work across every desktop window:

| Dimension | Legacy Built-In Dictation | Cloud Voice Tools (`~$15/mo`) | LOCVAK On-Device |
| :--- | :--- | :--- | :--- |
| **Voice & Text Uploaded** | Often cloud-assisted depending on OS mode | Uploaded to remote multi-tenant APIs | **`0` Bytes** (strictly on-device) |
| **Response Latency** | Inconsistent | `1.5s–2.5s` cloud queue + network hops | **`Sub-500ms`** local execution |
| **Airplane Mode / Offline** | Degraded or unavailable | Stops working completely | **100% Full Smart Formatting** |
| **Mid-Sentence Restarts** | Literal *"wait make that..."* clutter | Often leaks raw filler or stalls | **Resolved cleanly in real time** |
| **App-Aware Structure** | Raw box text dump | Cloud-LLM prompt wrapper | **Matches Gmail, Cursor, Slack & Word locally** |
| **Confidential Meetings** | Not built for discreet notes | Often injects awkward guest call bots | **Bot-free local call capture** |
| **Domain Jargon Precision** | Frequently corrupts team/code terms | Varies (`69.2%` baseline measured) | **`97.2%` recall · `0.0%` false flips** |

---

## Learn More

- **Technical Companion Note:** [Why We Built LOCVAK (Full Builder Article on locvak.com)](https://locvak.com/blog/why-we-built-locvak-local-voice-first-productivity-architecture)
- **Benchmark Verification Note:** [97.2% Domain Jargon Recall With Zero False Flips On-Device](https://locvak.com/blog/how-locvak-achieves-97-percent-jargon-accuracy-zero-false-flips-on-device)
- **Early Access:** [Reserve 3 Months Free at Launch (`$0`, No Credit Card)](https://locvak.com/#early-access)
