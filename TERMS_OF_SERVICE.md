# Terms of Service — Phoenix AI Bot

**Effective Date:** December 18, 2026  
**Last Updated:** December 21, 2026

By adding **Phoenix AI Bot** ("Phoenix", "the Bot") to a Discord server, mentioning `@Phoenix`, replying to Phoenix, starting or joining a voice caption session, or using any `/phoenix` command or interactive button, you agree to these Terms of Service ("Terms") and our [Privacy Policy](PRIVACY_POLICY.md). If you do not agree, do not use the Bot.

---

## 1. Description of Service

Phoenix is a Discord assistant offering:

- **AI Chat & Context (`/phoenix ask`, `@Phoenix` mentions, and replies to Phoenix):** Conversational answers and assistance in Discord channels using channel context, voice rosters, and opted-in captions.
- **Opt-In Live Voice Captions (`/phoenix join`):** Live English speech-to-text captions for regular Discord voice channels, displayed in a rolling caption panel inside that voice channel's text chat, with automatic profanity filtering enabled by default. Captions are never on by default.
- **Saved notes and personality** — Use `/remember` for your own preferences. Administrators can configure the server personality and share server-wide notes. Only save information you have permission to share with the audience and AI providers described in the Privacy Policy.
- **Voice AI & Chat Text-to-Speech:** Spoken answers in the call when a speaker addresses Phoenix, during follow-ups or conversation mode, or in response to shared captions with per-call participation consent, and spoken readouts of messages posted in the voice channel's chat, generated with Google's Gemini Live API.
- **Optional Cloned Voice (`/phoenix setupvoice`):** A voice profile, created only with your recorded consent, used to read your own chat messages.
- **Quotes, Reminders & Games (`/quote`, `/remind`, `/play`):** Server quote collections, personal reminders, text and voice trivia with a leaderboard, Werewolf, AI-judged Debate (in-memory transcripts only), and AI courtroom.
- **Opt-In Recaps, Catch-Up & Live Translation (`/recap`, `/catchup`, `/translate`, `/clear`, `/forgetme`):** Optional local storage of opted-in voice captions for recaps and search, plus live catch-up summaries and private live translation of opted-in captions using Google Gemini.
- **Opt-In Join Greetings & Weekly Wrap (`/greet`, `/setup`):** Optional voice join greetings (requiring both server and individual opt-in) and optional weekly server count summaries.

## 2. Eligibility & Discord Compliance

- You must comply with [Discord's Terms of Service](https://discord.com/terms) and [Community Guidelines](https://discord.com/guidelines).
- You must meet the minimum age required to use Discord in your country (at least 13 years old, or older where required by local law).

## 3. Consent, Visibility & User Responsibilities

- **Opt-In Per Microphone, Never On by Default:** Phoenix only transcribes audio from users who opt in themselves via `/phoenix join`, the **Share my captions** button, or **My Captions: ON** in `/phoenix settings`. No one can opt in another person, and you may not configure, modify, or use Phoenix to caption anyone who has not opted in.
- **Public Voice-Chat Visibility:** Shared captions are posted inside the voice channel's text chat and are visible to **everyone** with Discord permission to view that channel—including server members who have not opted in or are not currently in the voice call.
- **Background & Nearby Voices:** Opted-in microphones may pick up nearby voices or ambient audio. You are responsible for muting or stopping captions if unintended voices are present.
- **Legal Consent Compliance:** You are solely responsible for informing other participants in a voice channel that live captioning is active and for complying with all applicable local, state, national, and international laws regarding audio processing and consent.
- **Chat Readouts:** While chat TTS is on, messages you post in a voice channel's chat are sent to Google and read aloud to the call with your display name. Don't post there what you don't want read aloud.
- **Separate Opt-In Storage:** Saving captions for `/phoenix recap` is **off by default** and requires separate opt-in (`remember:True`, the panel's saving toggle, or **Save Captions: ON** in `/phoenix settings`).
- **Cloned Voices:** You may only create a voice profile of your own voice. Cloning or attempting to clone someone else's voice is prohibited.

## 4. Acceptable Use

You agree not to:

- Use Phoenix to harass, dox, impersonate, spam, or unlawfully record or transcribe individuals without required consent.
- Attempt to prompt-inject, abuse, overload, reverse-engineer, bypass rate limits or profanity filters, or disrupt the Bot or its hosting infrastructure.
- Use Phoenix for any unlawful purpose or in violation of Discord's policies.

Server moderators (`Manage Server` or `Moderate Members`) and session hosts may remove speakers (`/phoenix leave user:`), end voice sessions (`/phoenix leave all:True`), turn chat TTS on or off (`/tts`), or delete stored server/channel captions (`/phoenix clear`) at any time. Only the bot operator can change the AI provider (`/phoenix model`).

## 5. Accuracy, AI Limitations & Best-Effort Clearing

- **Automated Speech & AI Output:** Both speech captions and AI replies are generated automatically and may contain errors, omissions, or hallucinations. Do not rely on Phoenix for medical, legal, financial, emergency, or safety-critical decisions.
- **Profanity Filter:** Phoenix applies an automated profanity filter to live and saved captions by default on a best-effort basis; no automated filter is 100% exhaustive.
- **Best-Effort Panel Clearing:** Phoenix attempts to clear the live caption panel when a voice session ends normally, times out due to inactivity or max duration, or disconnects. However, Discord API errors, permission changes, or outages may leave the last panel message visible until removed by a server moderator.

## 6. Availability, Limits & Termination

- Phoenix is provided free of charge on a best-effort basis. We may enforce concurrent server limits, speaker limits, daily AI quotas, cooldowns, idle timeouts, or maximum session durations to keep the service stable.
- We reserve the right to modify, suspend, or discontinue Phoenix (or restrict access for any user or server that violates these Terms) at any time without prior notice.

## 7. Disclaimer of Warranties & Limitation of Liability

PHOENIX IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"** WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT. TO THE MAXIMUM EXTENT PERMITTED BY LAW, THE OPERATOR SHALL NOT BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES ARISING OUT OF OR RELATED TO YOUR USE OF THE BOT.

## 8. Changes to These Terms

We may update these Terms from time to time. The "Last Updated" date at the top reflects the latest revision. Continued use of Phoenix after changes take effect constitutes acceptance of the updated Terms.

## 9. Contact

Questions or reports regarding these Terms can be submitted via GitHub Issues:  
https://github.com/tipst3r/PhoenixAI-Agreements/issues
