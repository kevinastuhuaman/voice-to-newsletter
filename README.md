# voice-to-newsletter 🎙️ — Voice memo to published newsletter in 3 minutes.

<p align="center">
  <img src="assets/hero.png" alt="voice-to-newsletter hero" width="1100">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/AWS_SES-DD344C?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS SES">
  <img src="https://img.shields.io/badge/Ghost-15171A?style=for-the-badge&logo=ghost&logoColor=white" alt="Ghost">
  <img src="https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white" alt="Whisper">
</p>

A pipeline that turns a voice memo into a fully published Ghost newsletter in 3 minutes. Records audio, transcribes with Whisper, Claude structures it into newsletter format, Ghost API publishes, and email sends via a custom Mailgun-to-SES proxy built during a cost migration. End-to-end, voice to inbox.

> ⚠️ This is a closed-source project. The README documents the architecture and learnings.

## What it does

- Voice memo to published newsletter in ~3 minutes
- Whisper transcription with speaker diarization
- Claude structures raw transcript into newsletter sections (intro, body, CTA)
- Ghost CMS API for publishing (headless)
- Custom Mailgun-to-SES email proxy (drop-in SMTP replacement, saved $35/month)
- Cover image generation via Gemini Pro

## How it works

```
Voice memo
    |
    v
Whisper transcription (model size + language hints tuned for quality)
    |
    v
Claude structures content (intro, sections, CTA)
    |
    v
Gemini Pro generates cover image
    |
    v
Ghost API creates + publishes post
    |
    v
Ghost sends newsletter via custom SMTP relay (SES)
    |
    v
Subscribers receive email
```

The Mailgun-to-SES proxy was built when migrating email providers. Ghost expects Mailgun's SMTP interface, so the proxy provides the same interface backed by SES — drop-in replacement, zero Ghost config changes.

## Tech stack

- **Runtime:** Node.js CLI pipeline
- **AI:** Whisper (transcription), Claude (structuring), Gemini Pro (cover image)
- **CMS:** Ghost (self-hosted, headless API)
- **Email:** AWS SES via custom Mailgun-compatible SMTP proxy
- **Infra:** AWS Lightsail

## What I learned

- The bottleneck is always transcription quality, not AI structuring — investing in Whisper configuration (model size, language hints) paid off more than prompt engineering
- Migrating from Mailgun to SES saved $35/month but required building a proxy layer — Ghost expects Mailgun's SMTP interface, so I built a drop-in replacement
- 3 minutes is fast enough that I actually use it weekly — anything over 5 minutes and I'd procrastinate
