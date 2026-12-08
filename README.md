<div align="center">
  <img width="72" height="72" alt="Katheera logo" src="apps/web/public/logo.png">
  <h1>Katheera: AI Sebha</h1>
  <p>Say your azkar. Katheera counts them, on your device.</p>
  <p>
    <a href="https://katheera.mohamedramadan.dev">Web app</a> ·
    <a href="https://chromewebstore.google.com/detail/hajkcolmlblliodncplnekfjaonccifl">Chrome extension</a> ·
    <a href="https://katheera.mohamedramadan.dev/privacy">Privacy</a>
  </p>
</div>

Katheera (كثيرا) is a Chrome extension and web app that listens to your
microphone and counts your azkar as you say them: no tapping, no clicking, no
interruptions to your worship.

## Features

- 🎙️ **Hands-free**: just say your azkar naturally
- 🔒 **On-device AI**: your voice never leaves your browser
- 📴 **Offline**: the model runs locally after the first load (~3 MB download)
- 🔢 **Auto-counts** سبحان الله · الحمد لله · الله أكبر (more coming)
- 📅 **Daily reset**: counts start fresh every day
- 🌍 **English and Arabic** interface, with full right-to-left support

## How it works

A small keyword-spotting model, trained on Arabic zikr phrases, runs inside
your browser with WebAssembly. Every 250 ms it looks at the last second of
audio and decides whether you just said a zikr. No server, no cloud, no
subscription.

## What "Katheera" means

The name comes from a pattern found throughout the Quran: wherever Allah ﷻ
mentions remembrance (zikr), it is almost always paired with the word
**كثيرا** (katheera, _a lot_):

> يَا أَيُّهَا الَّذِينَ آمَنُوا اذْكُرُوا اللَّهَ ذِكْرًا كَثِيرًا
>
> وَالذَّاكِرِينَ اللَّهَ كَثِيرًا وَالذَّاكِرَاتِ

## The journey to on-device AI

| Approach                  | Verdict          | Reason                                                                         |
| ------------------------- | ---------------- | ------------------------------------------------------------------------------ |
| Web Speech API            | ❌ Dropped       | Chrome/Edge only; needs internet; sends audio to a server; stops on tab switch |
| Google Speech-to-Text     | ❌ Dropped       | Paid service, against the spirit of the app                                    |
| Pre-trained Vosk model    | ❌ Dropped       | Hundreds of MB; scored 40/100 vs. the Web Speech API's 89/100                  |
| Custom Edge Impulse model | ✅ Shipped today | Small, offline, private, free, works in any modern browser                     |
| Next-generation model     | 🚧 In progress   | Aims to handle new voices, fast recitation and more azkar                      |

## The model and its data

The next model is being trained now and will be published with a **model card**
that lists every data source and its licence. It will be trained only on:

- recordings from volunteers who agreed to it (you can [contribute yours](https://katheera.mohamedramadan.dev/contribute)),
- openly licensed datasets, and
- synthetic speech whose terms allow training models.

## Architecture

**Chrome extension**

```
Popup (index.html)
  │  sendMessage({action: "startMic"})
  ▼
background.js  (service worker: idle / starting / active / error)
  │  chrome.offscreen.createDocument()
  ▼
offscreen.html (microphone → AudioWorklet → resample to 16 kHz → normalize)
  │  postMessage(audio window)
  ▼
sandbox.html   (sandboxed iframe, relaxed CSP for WASM: runs the classifier)
  │  postMessage(scores)
  ▼
offscreen → background.js → chrome.storage + badge
  ▼
Popup (subscribes to storage changes and re-renders the counts)
```

**Web app** (`/app`): the same pipeline on the page itself, with counts in
`localStorage` and the model cached by a service worker for offline use.

Both use one detection policy (thresholds and cooldowns) from
`packages/audio-processing`, so they count the same way.

## Tech stack

- **Extension:** Vite, React 19, TypeScript, TanStack Router (hash history), Chrome MV3 offscreen + sandbox pages
- **Web app:** Next.js 16 (App Router), next-intl, deployed at [katheera.mohamedramadan.dev](https://katheera.mohamedramadan.dev)
- **Shared:** Tailwind CSS v4, shadcn-style components, Edge Impulse WASM model
- **Monorepo:** Turborepo + pnpm workspaces

## Project structure

```
apps/
  extension/          # Chrome extension
  web/                # Next.js: landing page, web counter (/app), voice contributions (/contribute), privacy
packages/
  model/              # Edge Impulse WASM model + loader
  audio-processing/   # resampling, normalization, detection policy
  azkar/              # azkar list, labels and texts
  i18n/               # English and Arabic messages
  lib/                # storage (daily counts) and settings
  ui/                 # shared React components
  styles/             # Tailwind theme
```

## Getting started

Requires Node.js 20+ and pnpm 9.

```bash
pnpm install
```

**Extension**

```bash
pnpm --filter extension build:chrome
```

Then open `chrome://extensions`, enable **Developer mode**, click **Load
unpacked** and choose `apps/extension/build/`.

**Web app**

```bash
pnpm --filter web dev
```

The counter works without any setup. The voice-contribution pages need the
variables in `apps/web/.env.example` (copy it to `apps/web/.env`).

## Supported azkar

| Zikr                     | Status        |
| ------------------------ | ------------- |
| سبحان الله               | ✅ Supported  |
| الحمد لله                | ✅ Supported  |
| الله أكبر                | ✅ Supported  |
| أستغفر الله              | 🚧 Next model |
| لا إله إلا الله          | 🚧 Next model |
| لا حول ولا قوة إلا بالله | 🚧 Next model |
| الصلاة على النبي ﷺ       | 🚧 Next model |

## Privacy

The counter processes your voice entirely on your device. No audio or counts
are sent anywhere. No account, no ads, no tracking.

The separate [contribute](https://katheera.mohamedramadan.dev/contribute) page
is the only place that uploads audio: voice samples you choose to record, with
your consent, to help train the model.

Read the full [privacy policy](https://katheera.mohamedramadan.dev/privacy).

## Roadmap

- [x] سبحان الله, الحمد لله and الله أكبر
- [ ] Next-generation model: more azkar, better on new voices and fast recitation
- [ ] Publish the model with a model card
- [ ] Session history and statistics
- [ ] Customizable daily targets
- [ ] Mobile

## Contributing

The most helpful thing right now is your voice: record a few azkar on the
[contribute](https://katheera.mohamedramadan.dev/contribute) page. Feedback and
issues are welcome too.

## License

Apache-2.0 is planned for the code and the model. Until a `LICENSE` file is
added, all rights are reserved.

Made by [Mohamed Ramadan](https://mohamedramadan.dev).
