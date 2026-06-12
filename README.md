# JWT Inspector

**Paste any JWT. Get the full picture.**

An [Aonami Labs](https://labs.aonamitech.com) open-source tool for developers and security engineers. Decodes any JSON Web Token and immediately shows you what it contains, what it grants, when it expires, and what's wrong with it — all in your browser, with no backend.

```
eyJhbGciOiJSUzI1NiIs…  →  header · payload · security audit · timeline
```

---

## What it does

1. **Full decode** — splits the token into header, payload, and signature. Renders every claim with type-aware formatting: timestamps become human dates with countdowns, arrays become pills, URLs become links, booleans get color chips.

2. **Expiry timeline** — a visual bar from `iat` → `nbf` → now → `exp`, with stats: token age, total lifetime, time remaining (or expired ago).

3. **Security audit** — a rule-based engine checks every standard concern:
   - Algorithm: `alg: none` is flagged CRITICAL; symmetric HMAC gets a warning; asymmetric RSA/EC passes.
   - Expiry: missing, past, or very long-lived tokens get graded and flagged.
   - Issuer (`iss`) and audience (`aud`) presence.
   - Subject, issued-at, JWT ID.
   - Elevated privilege scopes (`admin`, `*`, `superuser`).
   - Produces a 0–100 security score with a grade.

4. **BYOK AI analysis** — with your own API key, sends the decoded claims (never the signature) to your chosen provider and gets a plain-English security review: what the token grants, specific risks, prioritized fixes.

5. **Token history** — the last 8 tokens you inspected, stored in `sessionStorage` only. Cleared when the tab closes.

> **The engine decides, the AI narrates.** Every claim, timestamp, flag, and score is computed by deterministic rules. The model only explains what the engine already found.

---

## How to use

No build step. Open the HTML file directly:

```bash
open jwt-inspector.html
# or
python3 -m http.server 8901  # http://localhost:8901/jwt-inspector.html
```

Paste a JWT — Bearer prefix is stripped automatically. Results appear instantly.

Click **Load sample** to try it with a realistic RS256 token (expired, safe to inspect).

---

## AI analysis (BYOK, optional)

Add your own API key in the sidebar. Supports **Anthropic, OpenAI, Google, and Groq**.

The analysis prompt sends:
- Decoded header and payload (all claims)
- The security score and finding titles

It never sends the signature. The call goes directly from your browser to the selected provider — no proxy, no Aonami service in the middle.

---

## What JWT Inspector does not do

- **Does not verify signatures.** Verifying requires the public key or shared secret, which you hold, not a web tool. The tool explicitly states this.
- **Does not make network calls** for the core decode — no JWKS fetch, no issuer discovery. The decode is deterministic and offline.
- **Does not store anything** server-side. No telemetry, no logging, no upload.

---

## Security model

| Concern | What happens |
|---|---|
| Raw JWT pasted | Stays in your browser tab only |
| Signature | Never extracted to the AI call; never logged |
| API key | Held in memory for the tab only; sent to exactly one destination: the provider's API |
| History | Session storage only; cleared on tab close |
| Analytics | None |

---

## Disclaimer

JWT Inspector is a developer tool for inspection and learning. It decodes tokens faithfully; it does not cryptographically verify them. Do not use decoded claims for security decisions without independent verification against the issuer's JWKS endpoint.

## License

MIT © Aonami Labs. See [LICENSE](LICENSE).
