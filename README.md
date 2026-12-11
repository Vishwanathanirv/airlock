# Airlock

A firewall for LLM apps. It sits between your app and the model, blocks prompt injection, swaps secrets and personal data for placeholders before the model sees them, and checks replies for leaked system prompts and data smuggled out through image links. It speaks the OpenAI chat API, so using it means changing a base URL.

Live: https://llm-firewall-liard.vercel.app (runs in the browser, no keys)

## What it does

- Scans every message going in for prompt injection, jailbreaks and hidden instructions
- Swaps secrets and personal data for placeholders before the model sees them
- Treats retrieved documents as untrusted text, not as instructions
- Checks every reply for a leaked system prompt and for data smuggled out through image links
- Works with OpenAI, Gemini, Groq, a local Ollama, or anything with the same API
- Rate limits per key and keeps a redacted log of what it blocked
- A split-screen demo: the same attack unprotected and protected

## Run

```
npm install
npm run dev
npm test
```

As a proxy in front of your model:

```
UPSTREAM_URL=https://api.openai.com/v1 \
UPSTREAM_API_KEY=sk-... \
AIRLOCK_KEYS=key-for-your-app \
ADMIN_TOKEN=change-me \
npm run build && npm start
```

Then point your client's `baseURL` at Airlock. Needs Node 22.13 or newer.

MIT.
