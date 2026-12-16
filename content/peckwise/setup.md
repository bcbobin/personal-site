---
title: "Set up PeckWise's AI features"
description: "How to connect PeckWise's optional AI features: use your own Claude, OpenAI, Gemini or OpenAI-compatible API key, or your Claude subscription through your PC."
url: /peckwise/setup/
hidemeta: true
ShowReadingTime: false
ShowBreadCrumbs: false
ShowShareButtons: false
ShowPostNavLinks: false
disableShare: true
---

PeckWise uses an AI to read meal photos and nutrition labels, suggest and
import recipes, and pick the USDA food that fills in missing nutrients. The
nutrition numbers themselves always come from USDA lab data in the app.

You choose where the AI runs in **Settings → AI → Runs on**:

| Option | You need | You pay |
| --- | --- | --- |
| **Claude (Anthropic API key)** | An Anthropic Console account | Per request, to Anthropic |
| **OpenAI (API key)** | An OpenAI Platform account | Per request, to OpenAI |
| **Google Gemini (API key)** | A Google account | Free tier with daily limits, then per request |
| **Other (OpenAI-compatible)** | A key from a service like OpenRouter | Per request, to that service |
| **My PC (Claude subscription)** | A Windows PC with the photo service, Tailscale | Nothing extra: your Claude subscription |

An API key is the quickest start. The key stays on your phone, is never put in
backups, and is sent only to the provider you chose.

## Use an API key (about 5 minutes)

### Claude

1. Open [console.anthropic.com](https://console.anthropic.com) and sign up. This
   is separate from a Claude.ai subscription.
2. In **Billing**, add a payment method and some credit.
3. In **API keys**, tap **Create key**, name it "PeckWise" and copy it.
4. In PeckWise, open **Settings → AI**, choose **Claude (Anthropic API key)**,
   paste the key and tap **Test connection**.

### OpenAI

1. Open [platform.openai.com](https://platform.openai.com/api-keys) and sign in.
   This is separate from a ChatGPT subscription.
2. In **Billing**, add a payment method and some credit.
3. In **API keys**, tap **Create new secret key** and copy it. It is shown only
   once.
4. In PeckWise, choose **OpenAI (API key)**, paste the key and tap **Test
   connection**.

### Google Gemini

1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign
   in with a Google account.
2. Tap **Create API key** and copy it.
3. The free tier has daily limits. For more, turn on billing in Google Cloud.
4. In PeckWise, choose **Google Gemini (API key)**, paste the key and tap **Test
   connection**.

### Another service (OpenRouter, a local server, ...)

Any service with an OpenAI-style Chat Completions API works.

1. Create a key with the service, for example at
   [openrouter.ai/keys](https://openrouter.ai/keys).
2. In PeckWise, choose **Other (OpenAI-compatible)**.
3. Enter the service's API base URL (OpenRouter: `https://openrouter.ai/api/v1`),
   the key, and the model exactly as the service names it.
4. Tap **Test connection**.

### Choosing a model

Leave **Model** blank to use the provider's default. To use another model, type
its name as the provider lists it. Photo features need a model that reads images.
If the test says the model was refused, check the name.

## Use your Claude subscription through your PC

This runs the AI on your own Windows PC with the Claude desktop app's Claude
Code, signed in to your Claude subscription, so there is no API key and no
per-request bill. The phone reaches the PC over Tailscale, so the PC must be on.

1. Install [Tailscale](https://tailscale.com/download) on the PC and the phone,
   and sign in to the same account on both.
2. On the PC, install the PeckWise photo service:
   `tool/photo_service_windows.ps1 -Install` from the PeckWise repository. Sign
   in once with `-Login`. The service starts at logon and prints its pairing
   token; it is also in `%USERPROFILE%\.config\peckwise\photo_token`.
3. In PeckWise, open **Settings → AI**, choose **My PC (Claude subscription)**,
   and enter the service URL (`http://<the PC's Tailscale IP>:8787`) and the
   token.
4. Tap **Test connection**.

## Troubleshooting

- **"API key was rejected"**: copy the key again; make sure it is for the
  provider you chose.
- **"Too many requests or no credit left"**: add credit in the provider's
  billing page, or wait and try again.
- **"Refused the request … check the model name"**: clear the Model field to use
  the default, or type a model the provider lists.
- **"Could not reach …"**: check the phone's internet connection. For My PC, check
  the PC is on and Tailscale is connected on both devices.
