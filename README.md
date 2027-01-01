# TalkCard

A phone web app that helps deaf and hard-of-hearing people talk with people who don't sign.

Built by a team in December 2026.

## What it does

**Talk mode.** The phone listens to the other person and shows their words on the screen. You tap a reply or type one, and the phone says it aloud.

**Wait mode.** In a hospital or bank queue, set your number or name. The phone listens, then flashes and vibrates when you're called.

## How it works

- **One HTML page** uses the browser's own speech recognition and voice.
- **AI replies** come from a small Vercel function that calls Groq. It suggests three short replies that fit what was said.
- **If the AI fails**, the app uses built-in replies, so the conversation doesn't stop.

## Run it

Deploy the folder to Vercel and set `GROQ_API_KEY`. The key stays on the server and never reaches the phone.

## Limits

- Speech recognition makes mistakes, especially in noisy places.
- In Wait mode, the screen has to stay open.
