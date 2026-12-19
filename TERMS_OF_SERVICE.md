# Terms of Service — Phoenix AI Bot

**Effective Date:** December 18, 2026  
**Last Updated:** December 18, 2026

By adding **Phoenix AI Bot** ("Phoenix", "the Bot") to a Discord server, mentioning `@Phoenix`, replying to Phoenix, starting or joining a voice caption session, or using any `/phoenix` command or interactive button, you agree to these Terms of Service ("Terms") and our [Privacy Policy](PRIVACY_POLICY.md). If you do not agree, do not use the Bot.

---

## 1. Description of Service

Phoenix is a Discord assistant offering:

- **AI Chat & Context (`/phoenix ask`, `@Phoenix` mentions, and replies to Phoenix):** Conversational answers and assistance in Discord channels using channel context, voice rosters, and opted-in captions.
- **Opt-In Live Voice Captions (`/phoenix voice`):** Live English speech-to-text captions for regular Discord voice channels, displayed in a rolling caption panel inside that voice channel's text chat, with automatic profanity filtering enabled by default.
- **Opt-In Recaps & Search (`/phoenix recap`, `/phoenix clear`):** Optional local storage of opted-in voice captions for catch-up recaps, full-text search, and AI summaries.

## 2. Eligibility & Discord Compliance

- You must comply with [Discord's Terms of Service](https://discord.com/terms) and [Community Guidelines](https://discord.com/guidelines).
- You must meet the minimum age required to use Discord in your country (at least 13 years old, or older where required by local law).

## 3. Consent, Visibility & User Responsibilities

- **Opt-In Per Microphone:** Phoenix only transcribes audio from users who explicitly opt in via `/phoenix voice action:start publish:True`, `/phoenix voice action:join publish:True`, or the **Share my captions** button.
- **Public Voice-Chat Visibility:** Shared captions are posted inside the voice channel's text chat and are visible to **everyone** with Discord permission to view that channel—including server members who have not opted in or are not currently in the voice call.
- **Background & Nearby Voices:** Opted-in microphones may pick up nearby voices or ambient audio. You are responsible for muting or stopping captions if unintended voices are present.
- **Legal Consent Compliance:** You are solely responsible for informing other participants in a voice channel that live captioning is active and for complying with all applicable local, state, national, and international laws regarding audio processing and consent.
- **Separate Opt-In Storage:** Saving captions for `/phoenix recap` is **off by default** and requires separate opt-in (`remember:True` or **Toggle saving**).

## 4. Acceptable Use

You agree not to:

- Use Phoenix to harass, dox, impersonate, spam, or unlawfully record or transcribe individuals without required consent.
- Attempt to prompt-inject, abuse, overload, reverse-engineer, bypass rate limits or profanity filters, or disrupt the Bot or its hosting infrastructure.
- Use Phoenix for any unlawful purpose or in violation of Discord's policies.

Server moderators (`Manage Server` or `Moderate Members`) and session hosts may remove speakers (`/phoenix voice action:kick`), end voice sessions (`/phoenix voice action:stop`), switch the server AI provider (`/phoenix model`), or delete stored server/channel captions (`/phoenix clear`) at any time.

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
