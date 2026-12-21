# Privacy Policy — Phoenix AI Bot

**Effective Date:** December 18, 2026  
**Last Updated:** December 21, 2026

This Privacy Policy explains how **Phoenix AI Bot** ("Phoenix", "the Bot") handles voice audio, captions, chat messages, prompts, voice profiles, and Discord metadata. Phoenix is designed around **explicit opt-in consent, local speech recognition, and minimal data retention**.

---

## 1. Voice Audio Processing (Opt-In Only, No Recordings)

- **Captions Are Never On by Default:** Phoenix never subscribes to, listens to, or transcribes a user's microphone unless **that user** explicitly opts in, either by running `/phoenix join` themselves, pressing **Share my captions** on the caption panel, or turning **My Captions: ON** in `/phoenix settings`. Phoenix can sit in a call with other people without transcribing them. Nobody else (not a host, moderator, server owner, or the bot operator) can opt you in, and your opt-in does not carry over to later calls.
- **Local Speech Recognition:** Audio from opted-in speakers is decoded and transcribed **locally on the Bot's host server** using offline open-source speech models (NVIDIA Parakeet, Faster-Whisper, or Vosk). **Raw microphone audio is never sent to third-party cloud speech or AI services.**
- **No Audio Recording:** Audio is processed transiently in memory in short chunks and discarded after transcription. Phoenix **never writes call audio to disk**.
- **Instant Opt-Out:** Pressing **Stop sharing**, turning **My Captions: OFF**, running `/phoenix leave`, leaving the voice channel, or being removed by the host or a moderator (`/phoenix leave user:`) immediately ends your audio subscription, discards queued audio, and removes your section from the live panel.

## 2. Live Captions & Profanity Filtering (Default: No Persistent Storage)

- When you opt in, your recent phrases (up to the latest 4 per speaker) are filtered (severe slurs are replaced with `[removed]` and lighter profanity is hidden behind Discord spoilers), held temporarily in memory, and displayed in a single editable Discord message in that voice channel's text chat.
- **By default, nothing is saved to disk.** When a session ends, is stopped, or times out, in-memory caption buffers are cleared and the panel is edited to remove caption text on a best-effort basis.
- Anyone with Discord permission to view the voice channel's text chat can read live captions while displayed, including people who are not in the call. Discord handles message delivery under [Discord's Privacy Policy](https://discord.com/privacy).

## 3. Voice AI ("Hey Phoenix") & Chat Text-to-Speech

- **Voice AI:** When Voice AI is enabled for a call, the **text** of an opted-in speaker's caption is sent to Google's Gemini Live API when addressing Phoenix, during follow-ups or in conversation mode. For spontaneous replies without a wake phrase, the server or call must enable a participation mode and you must opt in for that call with `/participation participate:True`. This lets Phoenix send selected shared caption text to Gemini. Use `/participation participate:False` to turn off spontaneous replies to your captions. The request may include limited call context: the speaker's display name, recent captions from opted-in speakers, the call roster, and recent voice-chat messages. Audio is not sent; Gemini returns synthesized speech that Phoenix plays in the call.
- **Voice AI Tools:** During a Voice AI turn, Gemini may ask Phoenix for information about the current call (for example who is muted, recent voice-chat messages, server quotes, the trivia leaderboard, or TTS status). The results are sent to Gemini to form the spoken answer.
- **Chat Text-to-Speech:** While chat TTS is on for a call (it starts on by default when configured, and the host or a moderator can turn it off with `/tts disable` or the panel button), ordinary text messages posted in that voice channel's chat, by anyone, including people not in the call, are sent to Google's Gemini Live API to be read aloud with the author's display name. Bot, webhook, and system messages are ignored. Up to 8 recent chat messages are kept in memory as Voice AI context for the session.
- Google processes these requests under its own terms and [privacy policy](https://policies.google.com/privacy).

## 4. Optional Cloned Voice (`/phoenix setupvoice`, Default: OFF)

- **Separate Explicit Consent:** A voice profile is created only if you run `/phoenix setupvoice` yourself, record a reference sample, and read a consent statement that is checked before the profile is created. Phoenix records only your own stream during setup.
- **What Is Stored:** With the default local provider, the operator's desktop stores a numeric speaker embedding (not a recording) keyed to your Discord user ID. If the operator has enabled Google voice replication instead, your recordings are sent to Google to create a voice profile that Google stores, and Phoenix stores the mapping between your Discord ID and that Google voice ID. Raw recordings are not written to disk by Phoenix.
- **Use:** Your cloned voice is used only to read your own chat messages, and only if you turn it on in `/phoenix settings` or choose **Your own voice** in the voice picker.
- **Deletion:** You can delete your voice profile at any time with `/forgetme`, or request deletion through the contact link in Section 10.

## 5. Optional Saved Captions & Recaps (Default: OFF)

- **Separate Explicit Consent:** Live captioning alone does **not** store your speech. Your filtered caption lines are stored only if you separately opt in with `/phoenix join remember:True`, the panel's saving toggle, or **Save Captions: ON** in `/phoenix settings`.
- **What Is Stored (Only When Opted In):** Discord server ID, voice channel ID, user ID, display name at the time of speech, the filtered caption text, and timestamps.
- **Where & How:** In a local SQLite database on the Bot's host server (`/var/lib/phoenix-bot`), scoped by server and channel.
- **Access Controls:** `/phoenix recap` and `/phoenix ask` only use saved lines from channels the requesting user has Discord permission to view.
- **Automatic Expiration:** Saved lines are permanently deleted after the retention window (**default: 14 days**, configurable between 1 and 90 days).
- **Instant Deletion:** Any user can delete their own saved lines in a server with `/phoenix clear scope:my_memory`. Server moderators (`Manage Server` or `Moderate Members`) can delete a channel's or the whole server's saved lines (`scope:channel_memory` / `scope:server_memory`).

## 6. Other Stored Data

- **Saved notes** — When you use `/remember`, Phoenix stores your note, Discord user ID, server ID and visibility in the bot database until deletion. Personal notes can be sent to the configured chat provider described in Section 7 for your private `/ask` replies in that server. Set `context:False` to omit notes. Administrators can mark notes shared. Anyone in the server can view shared notes and Phoenix may send them to chat providers or Gemini for public replies and Voice AI. Use `/memory` to review notes, `/forget` to remove an individual note or `/forgetme` to erase the notes you saved across servers. Deleting a note does not retract previous messages or requests.
- **Personality and participation** — Server defaults are stored by server ID until changed or deleted. Your spontaneous reply opt-in lasts only for the current sharing session.
- **Quotes:** `/quote save` stores the quote text, the quoted user, and who saved it for that server until deleted with `/quote delete` or `/forgetme`. If no text is given, Phoenix uses the latest caption from the current call, which only exists if that speaker opted into captions (and is disabled when captions are `hidden`).
- **Trivia & Call Counts:** Trivia scores and basic call statistics (counts and durations, never transcripts) are stored per server for leaderboards and optional weekly wraps.
- **Reminders:** `/remind` stores your reminder text, target channel, and due time until delivered, cancelled, or deleted via `/forgetme`.
- **Preferences:** Your settings (such as your chosen reading voice, cloned-voice toggle, opt-in join greeting toggle, and translation language) are stored keyed to your Discord user ID.

## 7. AI Chat, Mentions, Summaries, Translation & Games (`/ask`, `@Phoenix`, `/recap ai:True`, `/catchup`, `/translate`, `/play`)

- **Triggered Explicitly:** Phoenix only generates AI text when a user runs `/ask`, `/recap ai:True`, `/catchup`, `/translate`, or `/play`, mentions `@Phoenix`, or replies to one of Phoenix's messages. Unmentioned chat is not sent to the AI assistant (see Section 3 for chat TTS).
- **Live Translation & Catch-Up:** When a user enables `/translate` or runs `/catchup` in a call (disabled when server captions are set to `hidden`), recent **opted-in** captions are sent to **Google Gemini** to generate the private translation or 3-bullet summary. Translations and catch-up buffers are kept only in memory and discarded when the call ends.
- **Debate Transcripts:** In `/play debate`, spoken lines from the two opted-in debaters are held **in memory only** for the active debate and discarded when the debate finishes (never written to disk). When AI judging is enabled, that in-memory transcript is sent to the configured AI provider to produce the verdict.
- **Context Sent to AI:** With `context:True` (default) or on mentions and replies, Phoenix may include your prompt, a few recent turns of in-memory AI chat history for that channel (resettable with `/clear scope:chat`), basic server and channel metadata, voice rosters and opted-in live or saved captions for channels you can view, and recent text messages in that channel.
- **Where AI Requests Are Processed:** Google's Gemini API (default for typed chat, live translation, and catch-up) under Google's [privacy policy](https://policies.google.com/privacy), or the operator's self-hosted AI bridge / configured hosted AI API.
- **Transient Chat Memory:** Channel AI chat history is kept **only in memory** and is cleared on `/clear`, bot restart, or server removal.

## 8. Operational Logs, Sharing & Security

- **Logs:** System logs record operational events only (startup status, server count, timings, and error codes). **Phoenix does not log voice audio, caption text, or prompts.**
- **No Selling:** We **do not sell, rent, or trade** user data, and do not share it with advertisers or data brokers. Data is sent to the AI and speech providers described above only to provide the Bot's features, or where required by law.
- **Security:** We use isolated service accounts, restricted file permissions, encrypted tunnels for the AI bridge, and Discord's end-to-end voice encryption (DAVE). Please avoid speaking or typing secrets (passwords, financial details, or ID numbers) where Phoenix is active.

## 9. Children's Privacy

Phoenix is not intended for children under the minimum age required to use Discord (13, or higher where required by local law). If you believe a child's data has been stored via Phoenix, contact us to have it removed.

## 10. Your Rights & Contact

You can stop transcription at any time (**Stop sharing** / `/leave`), reset AI chat history (`/clear scope:chat`), delete saved captions (`/clear scope:my_memory`), or erase all of your stored data and cloned voice profile at once with `/forgetme`. For other questions or deletion requests, open an issue at:

https://github.com/tipst3r/PhoenixAI-Agreements/issues
