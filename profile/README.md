# FraudLens

**Antifraud API** for signup / login: email reputation + live session coherence  
→ suggested **`allow` · `challenge` · `block`**. You keep the UX.

<p align="center">
  <a href="https://fraudlens.io">Website</a> ·
  <a href="https://fraudlens.io/docs/">Docs</a> ·
  <a href="https://fraudlens.io/get-started/">Get keys</a> ·
  <a href="https://fraudlens.io/blog/">Blog</a> ·
  <a href="https://fraudlens.io/shadow-compare/">Shadow compare</a>
</p>

```bash
# mailbox (EmailRep-shaped)
curl -H "X-Api-Key: fk_sk_…" https://fraudlens.io/v1/email/user@example.com

# live decision (hang frod.js first, then)
curl -X POST https://fraudlens.io/v1/assess \
  -H "X-Api-Key: fk_sk_…" -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","session_id":"ses_…","user_id":"YOUR_USER_ID","context":{"flow":"signup"}}'
```

### Start here (stars magnets)

| Repo | Why eng clones it |
|------|-------------------|
| **[fraudlens-examples](https://github.com/fraudlens-io/fraudlens-examples)** | Hang, curl, Express, OpenAPI, Postman, **WebRTC lab** |
| [webrtc-dns-lab](https://github.com/fraudlens-io/webrtc-dns-lab) | Free browser lab: ICE vs HTTP exit (BotD-style magnet) |
| [hang-snippet](https://github.com/fraudlens-io/hang-snippet) | One-file `FX.auto` hang |
| [fraudlens-openapi](https://github.com/fraudlens-io/fraudlens-openapi) | OpenAPI + Postman only |
| [fraudlens-js](https://github.com/fraudlens-io/fraudlens-js) · [fraudlens-python](https://github.com/fraudlens-io/fraudlens-python) · [fraudlens-go](https://github.com/fraudlens-io/fraudlens-go) · [fraudlens-php](https://github.com/fraudlens-io/fraudlens-php) | Thin MIT SDKs |

### Open vs closed

| Open (GitHub) | Closed (Cloud) |
|---------------|----------------|
| Clients, examples, OpenAPI, educational ICE lab | Scoring weights / matrices |
| Hang snippets (`fk_pk_*`) | Harvest DNS databases |
| EmailRep-compatible field map | Deep-billing internals |

### Why this ranks

Residential proxies look clean on IP lists. We publish the **signals eng can reproduce** (ICE ≠ HTTP) and sell the **decision API**. Same playbook as FingerprintJS OSS → Pro.

Blog: [Detect residential proxies](https://fraudlens.io/blog/detect-residential-proxy-dns-leak.html) · [WebRTC + ECS](https://fraudlens.io/blog/webrtc-ecs-signals.html)

### Topics

`antifraud` `email-reputation` `fraud-detection` `signup-fraud` `dns-leak` `webrtc` `emailrep` `openapi`
