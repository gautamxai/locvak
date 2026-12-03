<div align="center">
  <h1>Zero-Cloud Privacy Architecture &amp; Independent Network Verification</h1>
  <p><strong>Canonical Boundary:</strong> Zero voice or workspace text ever leaves your machine — verifiable at the OS firewall and packet layer in under 3 minutes.</p>
</div>

---

## Trust Packets, Not Marketing Badges

Almost every voice software company places confident privacy badges on its landing page. Security teams, general counsel, clinical compliance officers, and engineers know that true confidentiality is verified at the **network socket and packet layer** — not in Terms of Service prose.

<p align="center">
  <img src="../assets/card-zero-cloud-upload-engine.jpg" alt="LOCVAK — Local Sub-500ms Engine with 0 Bytes Voice or Text Uploaded" width="46%" />
  &nbsp;
  <img src="../assets/card-wifi-off-and-bot-free-calls.jpg" alt="LOCVAK — Zero Guest Bots, True Airplane Mode Test, and Offline File Support" width="46%" />
</p>

---

## "Zero Data Retention" Cloud Policies vs. True Local Execution

Many cloud dictation and AI tools advertise *"Enterprise Zero Data Retention"*. Even under strict ZDR agreements, holding your hotkey still transmits raw voice audio across external networks:

| Security Dimension | Cloud "Zero Data Retention" SaaS | LOCVAK Local On-Device Architecture |
| :--- | :--- | :--- |
| **Does voice audio cross the internet?** | **Yes** — uploaded via HTTPS/WebSocket per utterance | **Never (`0` bytes uploaded)** |
| **Exposed to CDN / load-balancer / GPU queues?** | **Yes** — traverses third-party multi-tenant routing | **No** — capture and processing remain inside local RAM |
| **Works inside Airplane Mode / SCIF / VPN lockdown?** | **No** — stalls or fails completely offline | **Yes** — 100% parity with Wi-Fi disabled |
| **Susceptible to silent cloud ToS or subprocessor changes?** | **Yes** — legal policy governs third-party storage | **No** — physical hardware containment on your desk |
| **Exposes "Hybrid Cloud" formatting leaks?** | Common when local transcription calls external LLMs | **Zero hybrid calls** — cleanup & formatting run locally |

> Read the full architectural comparison on [`locvak.com`](https://locvak.com/blog/zero-retention-cloud-policy-vs-true-local-air-gap).

---

## 3-Step Firewall & Packet Verification Playbook (Mac & Windows)

Security teams can verify LOCVAK independently before enterprise approval using standard endpoint tools:

### Step 1 — Hard Network Sever (Catching Hybrid Cloud Wrappers)
Some desktop tools transcribe raw words locally while quietly shipping the draft transcript to a remote cloud LLM to fix punctuation and strip fillers.
1. Enable **Airplane Mode** (turn Wi-Fi off and unplug Ethernet).
2. Open any app (Mail, Slack, Cursor, Word) and speak complex self-correcting speech with numbers, dates, and filler words (*"um send the Q4 brief wait make that Thursday at two for sixty to one hundred dollars"*).
3. **Pass Threshold:** Full punctuation recovery, mid-sentence self-correction, and app formatting finish in **sub-500ms** with zero network access.

### Step 2 — Process Socket Monitoring (`Little Snitch`, `LuLu`, `GlassWire`)
- **macOS:** Create a temporary outbound deny rule in **Little Snitch** or **Objective-See LuLu**. Dictate across multiple paragraphs and applications.
- **Windows:** Monitor process traffic inside **GlassWire** or **Windows Defender Firewall** with outbound block active.
- **Pass Threshold:** Zero outbound voice packets or transcript payloads emitted; dictation speed and output remain 100% intact.

### Step 3 — Deep Packet Capture (`Wireshark` / `tcpdump`)
Run passive packet capture while speaking confidential test strings:

```bash
# Example macOS interface inspection filter while testing offline voice dictation
sudo tcpdump -i en0 -n "(port 80 or port 443 or port 53)"
```

Confirm **zero unprompted DNS lookups or HTTPS audio/text upload streams** during dictation sessions.

---

## Transparent Operational Scope

LOCVAK avoids vague unqualified claims. Zero-cloud guarantees apply strictly and permanently to **100% of your voice audio, spoken dictation, transcripts, and drafted workspace text**. Standard software hygiene operations — such as future license activation, app version update checks, or anonymized non-content operational diagnostics — never contain a single byte of speech or user text and are documented transparently at [https://locvak.com/privacy](https://locvak.com/privacy).

---

## Compliance Readiness Guides on `locvak.com`

- [IT & Security Audit Playbook: How to Independently Verify Any Voice App Sends 0 Bytes](https://locvak.com/blog/how-to-verify-any-voice-app-sends-zero-data-firewall-guide)
- [HIPAA-Compliant Voice Typing: Patient Charts With Zero Cloud Exposure](https://locvak.com/blog/hipaa-compliant-voice-typing-zero-cloud-exposure)
- [US State Bar Ethics & ABA Rule 1.6: Protecting Attorney-Client Privilege Offline](https://locvak.com/blog/us-legal-ethics-state-bar-opinions-offline-voice-dictation)
- [US State Biometric Laws (Illinois BIPA, CCPA/CPRA, Texas CUBI & NY SHIELD)](https://locvak.com/blog/us-state-biometric-and-privacy-laws-bipa-ccpa-voice-dictation)
- [Europe GDPR, EU AI Act & Works Council Compliance Guide](https://locvak.com/blog/european-gdpr-eu-ai-act-and-works-council-offline-voice-ai)
- [CMMC 2.0, ITAR & FedRAMP Air-Gapped Reality for US Defense Teams](https://locvak.com/blog/us-govcon-itar-fedramp-defense-engineering-offline-dictation)
