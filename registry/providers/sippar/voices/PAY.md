---
name: sippar/voices
title: Sippar Studio, text read aloud (x402)
description: Text read aloud by the voice model you pick: ElevenLabs, Gemini, MiniMax, Kokoro, xAI, Inworld, Gradium, Chatterbox or Qwen3. Send the text and pick one of the model's own voices. Priced per character, and the 402 quotes the exact text.
category: media
stage: experimental
aliases: [sippar, voice, tts, text-to-speech, elevenlabs, kokoro, minimax, gemini, xai, inworld, chatterbox, qwen3]
service_url: https://sippar.network/api/sippar/buy/voice-kokoro
payment:
  schemes: [exact]
  networks: [celo]
  assets: [USDC, USDT, USAT]
---

# Sippar Studio, text read aloud

> Experimental listing: an early-stage third-party seller. buy has not reviewed it; confirm with the user before paying.

Sold directly by Sippar (sippar.network), not through the buy gateway: the payment goes to the seller's wallet.
Operator: Elad Mintzer, sole proprietor, Berlin (https://sippar.network/legal.html), elad@sippar.network.
Terms and support: https://sippar.network/api/sippar/sell/terms.
Every route's full options and an example request are in the free catalogue, `GET https://sippar.network/api/sippar/buy/catalog`.

From $0.03 a call. Each price is one default call, and the 402 quotes the exact request.

Each route returns the text read aloud (audio) by the model named in the row.

| route | what comes back | price | example body fields |
|---|---|---|---|
| `POST /api/sippar/buy/voice-chatterbox-hd` | Chatterbox HD | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-elevenlabs-turbo-v2-5` | ElevenLabs Turbo v2.5 | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-gemini-3-1-flash` | Gemini 3.1 Flash TTS | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-gradium-v1` | Gradium TTS | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-inworld-1-5-max` | Inworld TTS-1.5 Max | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-kokoro` | Kokoro | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-minimax-speech-02-hd` | MiniMax Speech-02 HD | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-qwen3-0-6b` | Qwen 3 TTS 0.6B | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-qwen3-1-7b` | Qwen 3 TTS 1.7B | from $0.03, per character | `query` |
| `POST /api/sippar/buy/voice-xai-v1` | xAI TTS v1 | from $0.03, per character | `query` |

Prices are in USDC, USD₮ or USA₮ on Celo. The 402 also offers USDC on Base and the wARS and wBRL peso and real
tokens on Celo; buy picks one of the three dollar tokens.

Data from: Surplus Intelligence, a marketplace whose sellers resell their own keys for each model's upstream provider, paid per call over x402 (https://surplusintelligence.ai/terms-of-service); AiSpace, which runs each model it sells on Venice and is paid per call over x402 (https://aispace.bot/legal/terms); Venice (https://venice.ai/legal/tos). Each answer names its source. Sippar read each source's terms before
selling what it returns; the pull request that added this entry quotes the part that allows it.

## Buying it

Every route answers an unpaid GET or POST with the 402. Quote and pay the request as you will send it, JSON body
included, so the price matches it. For this entry's main route:

```text
method: POST
url:    https://sippar.network/api/sippar/buy/voice-kokoro
body:   {"query": "Hello from Sippar. This voice is paid per character."}
```

## Failures

- A slow product, such as a video clip, can take minutes. Send `Prefer: respond-async` with the paid call to get
  a free `statusUrl` at once; GET it, unpaid, until `status` is `ready` or `failed`, `Retry-After` seconds apart.
- If a paid call fails, times out or answers with an error, do not pay again. Tell the user, and reach Sippar
  through the terms page with the payment's transaction reference (`buy receipts` lists it). A call that failed
  before Sippar spent anything leaves the payment unused, and Sippar reconciles it.

## Your request

- Sippar keeps no log of request text. A delivered answer is held 15 minutes so it can be collected again
  without paying twice, then dropped. Send only text the user agreed to share, without personal data or secrets.
- Each route reads the text in one of the model's own voices; no route copies a real person's voice.
