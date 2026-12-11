# Airlock

A firewall for LLM apps. It sits between your app and the model, blocks prompt injection, swaps secrets and personal data for placeholders before the model sees them, and checks replies for leaked system prompts and data smuggled out through image links. It speaks the OpenAI chat API, so using it means changing a base URL.

Live: https://llm-firewall-liard.vercel.app (runs in the browser, no keys)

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

## Limits

- On public human-written attacks it caught 56.0% with a 2.8% false-alarm rate. One layer, not a guarantee.
- English only. Personal data detection is tuned for India, plus cards, IBAN and email.
- Streaming is off: the whole reply is checked before you see any of it.
- The event log lives in memory (last 500 verdicts, personal data already redacted).

MIT.
