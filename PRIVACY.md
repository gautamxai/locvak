# LOCVAK Privacy Architecture

**Canonical Policy:** **Zero voice or text ever leaves your machine.**

**LOCVAK** (pronounced *"Loh-vak"*, [https://locvak.com](https://locvak.com)) is engineered for professionals and regulated organizations across healthcare (HIPAA), legal services (ABA Model Rule 1.6), financial advisory (SEC / FINRA / MNPI), and software engineering who cannot expose client speech or internal workspace text to external cloud servers.

## Architectural Privacy Boundaries

1. **Zero Speech or Transcript Uploads:** All microphone capture, acoustic decoding, disfluency cleanup, spoken self-correction, and app-aware formatting run strictly locally on your macOS or Windows machine. `0` bytes of voice audio, transcripts, or drafted workspace text leave your device.
2. **Airplane Mode Parity:** Core voice-first productivity, spoken self-correction, and app-aware formatting run completely offline with Wi-Fi and Ethernet disabled.
3. **Ephemeral Audio Capture Memory:** Raw microphone frames are held transiently during active capture and cleared immediately after formatted text is placed at your cursor. User history remains strictly local on your machine.
4. **Transparent Operational Scope:** Unlike ambiguous blanket claims, LOCVAK explicitly scopes zero-cloud guarantees to your voice and workspace text. Standard software operations—such as license activation checks, app version updates, or anonymized non-content diagnostics—never contain audio samples, spoken transcripts, or workspace text, and are transparently governed in Privacy & Terms documentation at [https://locvak.com/privacy](https://locvak.com/privacy).

## Independent Verification Guides

- Step-by-step firewall & packet verification (`Airplane Mode`, `Little Snitch`, `LuLu`, `GlassWire`, `Wireshark`): [`docs/ZERO_CLOUD_VERIFICATION.md`](./docs/ZERO_CLOUD_VERIFICATION.md)
- IT Audit Playbook on `locvak.com`: [https://locvak.com/blog/how-to-verify-any-voice-app-sends-zero-data-firewall-guide](https://locvak.com/blog/how-to-verify-any-voice-app-sends-zero-data-firewall-guide)
- *"Zero Data Retention" Cloud Policies vs. True Local Execution*: [https://locvak.com/blog/zero-retention-cloud-policy-vs-true-local-air-gap](https://locvak.com/blog/zero-retention-cloud-policy-vs-true-local-air-gap)
