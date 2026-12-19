# Privacy Policy — Phoenix AI Bot

**Effective Date:** December 18, 2026  
**Last Updated:** December 18, 2026

This Privacy Policy explains how **Phoenix AI Bot** ("Phoenix", "the Bot") handles voice audio, captions, chat prompts, and Discord metadata. Phoenix is designed around **explicit opt-in consent, local offline speech recognition, and minimal data retention**.

---

## 1. Voice Audio Processing (No Recordings, No Cloud Speech APIs)

- **Opt-In Only:** Phoenix never subscribes to or transcribes a user's microphone unless that user explicitly opts in via `/phoenix voice action:start publish:True`, `/phoenix voice action:join publish:True`, or the **Share my captions** button.
- **100% Local Offline Speech Recognition:** Audio streams from opted-in speakers are decoded and transcribed **locally on the Bot's host server** using offline open-source speech models (NVIDIA Parakeet TDT, Faster-Whisper, or Vosk). **Raw voice audio is never sent to third-party cloud speech APIs.**
- **No Audio Recording:** Audio packets are processed transiently in memory in short chunks and immediately discarded after transcription. Phoenix **never writes audio recordings to disk**.
- **Instant Opt-Out:** Clicking **Stop sharing**, running `/phoenix voice action:leave`, leaving the voice channel, or being removed via `/phoenix voice action:kick` immediately terminates your audio subscription, discards queued audio, and removes your section from the live panel.

## 2. Live Captions & Profanity Filtering (Default: No Persistent Storage)

- When you opt into live captions (`publish:True` or **Share my captions**), your recent phrases (up to the latest 4 phrases per speaker) are filtered for profanity by default, held temporarily in memory, and displayed in a single editable Discord embed in that voice channel's text chat.
- **By default, nothing is saved to disk.** When a session ends, is stopped, or times out, in-memory caption buffers are cleared and the panel message is edited to remove caption text on a best-effort basis.
- Anyone with Discord permission to view the voice channel's text chat can read live captions while displayed, and Discord handles message delivery under [Discord's Privacy Policy](https://discord.com/privacy).

## 3. Optional Opt-In Memory & Recaps (Default: OFF)

- **Separate Explicit Consent:** Live captioning alone does **not** store your speech. Your filtered caption lines are stored only if you separately opt in using `remember:True` or by clicking **Toggle saving** (indicated by a `SAVING` label next to your name on the panel).
- **What Is Stored (Only When Opted In):** Discord server (guild) ID, voice channel ID, user ID, display name/username at the time of speech, the filtered transcribed text phrase, and timestamps (creation and expiration).
- **Where & How It Is Stored:** Stored locally in an isolated SQLite database on the Bot's host server (`/var/lib/phoenix-bot`), scoped strictly by server and channel.
- **Access Controls:** `/phoenix recap` strictly verifies that the requesting user has Discord `View Channel` permission for each channel before displaying or searching any saved lines from that channel.
- **Automatic Expiration:** Stored lines are automatically and permanently deleted after a short retention window (**default: 14 days**, configurable between 1 and 90 days).
- **Instant Deletion:**
  - Any user can immediately delete all of their own saved lines in a server using `/phoenix clear scope:my_memory`.
  - Server moderators (`Manage Server` or `Moderate Members`) can immediately delete all saved lines for a channel (`scope:channel_memory`) or the entire server (`scope:server_memory`).

## 4. AI Chat, Mentions & Summaries (`/phoenix ask`, `@Phoenix`, `/phoenix recap ai:True`)

- **Triggered Explicitly:** Phoenix only invokes AI text generation when a user explicitly runs `/phoenix ask`, runs `/phoenix recap ai:True`, mentions `@Phoenix`, or replies directly to one of Phoenix's messages. Normal unmentioned chat is ignored.
- **Context Sent to AI:** When `context:True` (default) or on `@Phoenix` mentions/replies, Phoenix may include the user's prompt, up to 3 recent turns of in-memory AI chat history for that channel (resettable anytime via `/phoenix clear scope:chat`), basic server/channel metadata, live voice rosters for channels the user can view, opted-in saved/live voice captions for channels the user can view, and (only if Message Content is enabled by the operator) up to 10 recent text messages in that channel.
- **Where AI Requests Are Processed:** AI text prompts are routed over an encrypted tunnel to the operator's self-hosted AI bridge (which may use local models such as Qwen/Ollama or the operator's configured AI provider subscriptions) or a configured hosted AI API fallback.
- **Transient Chat Memory:** Multi-turn channel chat history is kept **only in memory** (capped at 3 turns per channel, LRU-bounded, cleared on `/phoenix clear`, bot restart, or server removal) and is never written to disk.

## 5. Operational Metadata & Logs

- **Safe Diagnostic Logs:** System logs record only operational events (startup status, server count, interaction acknowledgement timing, numeric speech/AI latency in milliseconds, and Discord error codes). **Phoenix does not log voice audio, transcript text, or user prompts.**

## 6. Data Sharing & Monetization

- We **do not sell, rent, or trade** any user data.
- We **do not** share voice audio, captions, or prompts with advertisers or data brokers.
- Data is processed solely to provide the Bot's Discord features, except where disclosure is required by applicable law.

## 7. Security

We apply standard technical safeguards on the Bot host, including isolated service user permissions, read-only system confinement (`ProtectSystem=strict`), restricted database directory permissions (`0700`), encrypted SSH tunneling for the AI bridge, and Discord end-to-end voice encryption (DAVE). Please avoid speaking or typing sensitive secrets (passwords, financial details, or personal identification numbers) in Discord channels where Phoenix is active.

## 8. Children's Privacy

Phoenix is not intended for children under the minimum age required to use Discord (13, or higher where required by local law). If you believe a child under the applicable age has stored data via Phoenix, please contact us to have it removed promptly.

## 9. Your Rights & Contact

You can stop voice transcription at any time (**Stop sharing** / `/phoenix voice action:leave`), reset channel AI chat history (`/phoenix clear scope:chat`), and delete saved captions immediately (`/phoenix clear scope:my_memory`). For additional privacy questions or data-deletion requests, please open an issue at:

https://github.com/tipst3r/PhoenixAI-Agreements/issues
