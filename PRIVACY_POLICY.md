# Privacy Policy — Phoenix AI Bot

**Effective Date:** December 18, 2026  
**Last Updated:** December 18, 2026

This Privacy Policy explains how **Phoenix AI Bot** ("Phoenix", "the Bot") handles voice audio, captions, and Discord metadata. Phoenix is designed around **explicit opt-in consent, local offline processing, and minimal data retention**.

---

## 1. Voice Audio Processing (No Recordings, No Cloud Speech APIs)

- **Opt-In Only:** Phoenix never subscribes to or transcribes a user's microphone unless that user explicitly opts in via `/speech start publish:True`, `/speech join publish:True`, or the **Share my captions** button.
- **Local Offline Recognition:** Audio streams from opted-in speakers are decoded and transcribed **locally on the Bot's host server** using offline open-source speech models (NVIDIA Parakeet TDT, Faster-Whisper, or Vosk). **Voice audio is never sent to third-party cloud speech APIs or external AI providers.**
- **No Audio Recording:** Audio packets are processed transiently in memory in short chunks and immediately discarded after transcription. Phoenix **never writes audio recordings to disk**.
- **Instant Opt-Out:** Clicking **Stop sharing**, running `/speech leave`, leaving the voice channel, or being removed via `/speech kick` immediately terminates your audio subscription, discards any buffered/queued audio, and removes your section from the live panel.

## 2. Live Captions (Default: No Persistent Storage)

- When you opt into live captions (`publish:True` or **Share my captions**), your recent phrases (up to the latest 4 phrases per speaker) are held temporarily in memory and displayed in a single editable Discord embed in that voice channel's text chat.
- **By default, nothing is saved to disk.** When a session ends, is stopped, or times out, in-memory caption buffers are cleared and the panel message is edited to remove caption text on a best-effort basis.
- Note that anyone with Discord permission to view the voice channel's text chat can read live captions while displayed, and Discord itself handles message delivery under [Discord's Privacy Policy](https://discord.com/privacy).

## 3. Optional Opt-In Memory & Recaps (Default: OFF)

Phoenix includes an optional memory feature for `/speech recap` and `/speech search`.

- **Separate Explicit Consent:** Live captioning alone does **not** store your speech. Your captioned lines are stored only if you separately opt in using `remember:True` on `/speech start` / `/speech join` or by clicking **Toggle saving** (indicated by a `SAVING` label next to your name on the panel).
- **What Is Stored (Only When Opted In):**
  - Discord server (guild) ID, voice channel ID, user ID, display name/username at the time of speech, the transcribed text phrase, and timestamps (creation and expiration).
- **Where & How It Is Stored:**
  - Stored locally in an isolated SQLite database on the Bot's host server (`/var/lib/phoenix-bot`), scoped strictly by server and channel.
- **Access Controls:**
  - `/speech recap` and `/speech search` return ephemeral (private-to-you) results and strictly verify that you have Discord `View Channel` permission for each channel before showing any saved lines from that channel.
- **Automatic Expiration:**
  - Stored lines are automatically and permanently deleted after a short retention window (**default: 14 days**, configurable by the operator between 1 and 90 days).
- **Instant Self-Service Deletion:**
  - Any user can immediately delete all of their own saved lines in a server at any time using `/speech forget` (default `scope:mine`).
  - Server moderators (`Manage Server` or `Moderate Members`) can immediately delete all saved lines for a channel (`/speech forget scope:channel`) or the entire server (`/speech forget scope:server`).

## 4. Operational Metadata & Logs

- **In-Memory Session State:** While a session is active, Phoenix reads Discord guild IDs, voice channel IDs, voice states (connected/muted status), and display names/usernames to render the live panel and enforce permissions and capacity limits.
- **Safe Diagnostic Logs:** System logs record only operational events (such as startup status, server count, interaction acknowledgement latency, numeric speech-inference timings, and Discord error codes). **Phoenix does not log voice audio, transcript text, or private user content.**
- **No Unrelated Message Access:** Phoenix does **not** request Discord's privileged Message Content Intent and does not read regular chat messages or direct messages (DMs).

## 5. Data Sharing & Monetization

- We **do not sell, rent, or trade** any user data.
- We **do not** share voice audio or transcripts with advertisers, data brokers, or third-party AI services.
- Data is processed solely to provide the Bot's Discord features, except where disclosure is required by applicable law.

## 6. Security

We apply standard technical safeguards on the Bot host, including isolated service user permissions, read-only system confinement (`ProtectSystem=strict`), restricted database directory permissions (`0700`), and Discord end-to-end voice encryption (DAVE). No system is 100% immune to risk, so please avoid speaking sensitive secrets (such as passwords, financial details, or personal identification numbers) while sharing captions.

## 7. Children's Privacy

Phoenix is not intended for children under the minimum age required to use Discord (13, or higher where required by local law). If you believe a child under the applicable age has stored data via Phoenix, please contact us to have it removed promptly.

## 8. Your Rights & Contact

You can stop transcription at any time (**Stop sharing** / `/speech leave`) and delete any saved lines immediately (`/speech forget`). For additional privacy questions or data-deletion requests, please open an issue at:

https://github.com/tipst3r/PhoenixAI-Agreements/issues
