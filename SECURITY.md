# Security

## Report a vulnerability

Use **Report a vulnerability** on the repository's Security tab (GitHub private reporting). Please do not open a public issue for a security problem.

## Scope

The scanner in `packages/core/`, the proxy in `apps/api/`, the demo in `apps/web/`, and the `Dockerfile` and `vercel.json`. Only the latest commit on `main` is supported.

## Threat model

Airlock is a filter in front of a model, so it has two jobs: stop hostile text reaching the model or the user, and stay safe itself while doing it.

| Asset | Who might attack it | How | Defence |
| --- | --- | --- | --- |
| The model's instructions and the app's data | A user, or an author of a retrieved document | Direct or indirect prompt injection, hidden or encoded text | `normalize.ts` strips invisible and look-alike characters, `rules.ts` and `classifier.ts` score the text and every decoded layer, `firewall.ts` applies the policy |
| Secrets and personal data | A user pasting them, or a model repeating them | Cards, Aadhaar, PAN, IBAN, keys sent to a third party | `dlp.ts` finds them with validators (Luhn, Verhoeff, mod-97) and swaps them for placeholders; secrets are never restored |
| The system prompt and user data | A model that was tricked | Prompt leak, or a markdown image link that carries data out | A canary in the system prompt, overlap checks, and exfiltration-link checks on the answer, which is withheld if one fires |
| The upstream provider key and bill | A client of the proxy, or a leaked client key | Calling `/v1/chat/completions` without limit | Client keys (`AIRLOCK_KEYS`), compared in constant time; 60 chats a minute per key; unknown keys share their address's budget; the provider key never leaves the server |
| The policy and the event log | Anyone on the network | Reading verdicts, or loosening the policy | `/api/events` and `/api/policy` need `x-admin-token`, are limited to 20 a minute, and are closed when `ADMIN_TOKEN` is not set; policy input is validated with zod |
| The proxy itself | Anyone sending requests | Oversized bodies, spoofed `X-Forwarded-For` | Body limit 2 MB, 200 messages, 200,000 characters each; forwarded headers are trusted only for the hops set in `trustProxy` (default none); upstream calls time out at 60 s |
| Logs | Anyone who can read them | Personal data in the event log | Previews and evidence are scrubbed before they are stored, whatever the policy does on the way to the model |

## What this does not protect against

- A determined attacker with new phrasing. Detection is rules and statistics. On real public data Airlock caught 56.0% of human-written attacks (see the README). Keep the model's own permissions small.
- Attacks in languages other than English, apart from the hidden-text and encoding checks.
- Running without keys. With `AIRLOCK_KEYS` unset the proxy is open, which is meant for development only.
- A compromised upstream provider, or a compromised host or container.
- Personal data outside the formats it knows. Detection is tuned for India plus cards, IBAN, email and international phones.

## Known limits

- The event log lives in memory (last 500 verdicts) and is lost on restart. Rate limits are per process, so several instances multiply them.
- Streaming is off, because the whole answer is checked before the user sees any of it.
- The API serves the built web app itself and sets Helmet's defaults except the content security policy, which is off for that static page.
- The browser demo runs the whole firewall and a made-up bot locally. It sends nothing to a server and needs no keys.

## Dependencies

GitHub Dependabot alerts are on and none are open. The lockfile is committed.
