<div align="center">

# 🇧🇩 Uprint • Bijoy 1971

### বিজয়ের দিন — স্মৃতিগুলো হোক অমলিন।

**Type `161971`. Watch 1971 come out of the printer.**

An interactive Victory Day experience where a forgotten morning feeds out of a printer,
line by line, on a full-tray **A4** sheet — and you take it home as a **video**.

[**▶ Live Demo**](https://mssohan.github.io/uprint-bijoy-1971/) ·
[**Report a bug**](https://github.com/MSSohan/uprint-bijoy-1971/issues) ·
[**Uprint**](https://uprintbd.com)

![HTML5](https://img.shields.io/badge/HTML5-single--file-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-0-006a4e?style=flat-square)
![Assets](https://img.shields.io/badge/image%20%2B%20audio%20assets-0-c81e30?style=flat-square)
![Export](https://img.shields.io/badge/export-WebCodecs%20%2B%20MediaRecorder-0a8f5f?style=flat-square)
![License](https://img.shields.io/badge/code-MIT-1673c7?style=flat-square)

![GitHub stars](https://img.shields.io/github/stars/MSSohan/uprint-bijoy-1971?style=flat-square&color=f7941d)
![GitHub forks](https://img.shields.io/github/forks/MSSohan/uprint-bijoy-1971?style=flat-square&color=006a4e)
![Last commit](https://img.shields.io/github/last-commit/MSSohan/uprint-bijoy-1971?style=flat-square)
![Repo size](https://img.shields.io/github/repo-size/MSSohan/uprint-bijoy-1971?style=flat-square)

<!-- Add docs/screenshot.png (1280×640) and uncomment:
![Uprint Bijoy 1971](docs/screenshot.png)
-->

</div>

---

## কেন `161971`?

> **১৬** — বিজয়ের দিন। **১৯৭১** — বিজয়ের বছর।
> দুটো পাশাপাশি বসালেই কোড: **161971**.

The unlock code isn't random. It's the date itself — **16** December, **1971**.
Type it, and the machine wakes up.

---

## What happens in 20 seconds

| | |
| --- | --- |
| **১ · কোড দিন** | A six-digit keypad. Bengali or English numerals, paste works, `Enter` submits. Wrong code shakes; the hint never lets you stay stuck. |
| **২ · প্রিন্ট দেখুন** | The printer powers on. The head travels the slot. The A4 sheet feeds out **top-first** in 140 micro-steps — green header, then the 1971 photograph, then the caption. Sound is synthesized live: whir, stepper ticks, paper tear. |
| **৩ · স্মৃতি নিন** | The sheet lifts off the tray into confetti in flag colours. Download the whole sequence as a **WebM video with sound**, or the page as a **print-ready A4 PNG**. Share it straight from the browser. |

**1 file · 0 dependencies · 0 image assets · 0 audio assets · 0 network calls at runtime.**

---

## Why this is not just another landing page

🖨️ **A printer that behaves like a printer.**
The sheet emerges from the slot, not from thin air. The slot lip is drawn *over* the paper, a contact shadow sits on the deck, the head glows as it crosses, and the page reveals top-first — exactly the order ink meets paper.

📄 **True A4, full tray.**
Page ratio is `297 / 210`, spanning the printer's full output width. The layout solver keeps the whole sheet on screen **without ever shrinking the printer** — on phones it's full-bleed, on desktop it's a centred poster stage.

🎨 **Every pixel is code.**
The 1971 photograph — flag, crowd, topis, birds, colonial building, film grain, scratches — plus the printer, brush strokes, red sun and Smriti Soudho are painted with Canvas 2D. There is not a single `.jpg` in this repo.

🔊 **Every sound is math.**
Keypad taps, error buzz, unlock chime, motor whir, paper tear, confetti pop and an original victory motif are generated with the Web Audio API. No `.mp3` either.

🎬 **A video encoder living in one HTML file.**
Export re-renders the sequence frame-by-frame through **WebCodecs**, renders the soundtrack deterministically in an `OfflineAudioContext`, and muxes **VP9 + Opus into WebM** with a hand-written EBML muxer — no ffmpeg.wasm, no server, no upload. Where WebCodecs is missing, it falls back to `MediaRecorder`.

🔒 **Nothing leaves the device.**
No backend, no analytics, no cookies. Your video is born in your browser and handed straight to your downloads.

---

## Under the hood

```
                       ┌──────────────────────────┐
   OTP 161971  ──────► │  world: step() + draw()  │ ──► live canvas (60 fps)
                       └──────────────────────────┘
                                   │  export
                                   ▼
        fixed Δt = 1/30 s, 600 frames, deterministic re-simulation
                                   │
             ┌─────────────────────┴─────────────────────┐
             ▼                                           ▼
   VideoEncoder (VP9/VP8)                  OfflineAudioContext → AudioEncoder (Opus)
             │                                           │
             └──────────────► EBML muxer ◄───────────────┘
                                   │
                                   ▼
                        uprint-bijoy-1971.webm  ⬇
```

Sprites (background, printer, vignette) are pre-rendered once per resize. Only paper, particles and grain are drawn per frame. DPR is capped at 2, confetti at 240, and the export loop respects encoder backpressure so the UI never freezes.

---

## Try it locally

```bash
git clone https://github.com/MSSohan/uprint-bijoy-1971.git
cd uprint-bijoy-1971
npx serve .          # or: python3 -m http.server 8080
```

Open the local URL, type **161971**, press Enter. That's the whole setup.

> Fonts come from Google Fonts. Offline, everything still runs on the system Bengali fallback.

---

## Ship it on GitHub Pages

```bash
# from your project folder, with index.html present
git add index.html README.md LICENSE .gitignore
git commit -m "feat: A4 print experience — OTP 161971, WebM export, synthesized audio"
git push origin main
```

Then: **Settings → Pages → Source: Deploy from a branch → `main` → `/ (root)` → Save.**
In about a minute the demo link at the top of this README goes live. Put the same URL in **About → Website**.

---

## Controls

| Input | Action |
| --- | --- |
| `0–9` / `০–৯` | Enter code (physical or on-screen keypad) |
| `Backspace` / `⌫` | Delete digit |
| `Enter` | Submit at 6 digits |
| `Ctrl/Cmd + V` | Paste the code anywhere on the intro screen |
| **অটো-ডেমো** | Types the code for you, with sound |
| **গতি ১× / ২×** | Playback speed while printing |
| **স্কিপ ⏭** | Jump to the finished sheet |
| 🔊 header toggle | Mute / unmute everything |

---

## Export specs

| | Video | Image |
| --- | --- | --- |
| File | `uprint-bijoy-1971.webm` | `uprint-bijoy-1971-a4.png` |
| Size | 1080 × 1350 (or 720 × 900) | 1240 × 1754 px |
| Frame rate / length | 30 fps · ~20 s | — |
| Codecs | VP9 (or VP8) + Opus 128 kbps | PNG |
| Audio | Deterministic offline render, always in sync | — |
| Fallback | `MediaRecorder` real-time capture | always available |

If a browser blocks the automatic download, a large **ভিডিও নামান** button stays on screen — one tap and it's yours.

---

## Browser support

| Browser | Animation | Sound | A4 PNG | Video |
| --- | :-: | :-: | :-: | --- |
| Chrome / Edge · desktop & Android | ✅ | ✅ | ✅ | WebCodecs → WebM |
| Firefox | ✅ | ✅ | ✅ | WebCodecs, else MediaRecorder |
| Safari 16.4+ · macOS / iOS | ✅ | ✅ | ✅ | MediaRecorder fallback |
| In-app webviews (Facebook, Messenger) | ✅ | ✅ | ✅ | often unsupported → PNG offered |

Audio begins after the first interaction, per browser autoplay policy.

---

## Make it yours

Everything tunable lives at the top of the script and in `:root`.

```js
const CODE       = '161971';  // unlock code
const STEPS      = 140;       // paper feed micro-steps
const PRINT_DUR  = 14;        // seconds of printing
const REVEAL_DUR = 1.95;      // lift-off
const EXP_TOTAL  = 20;        // video length (s)
const EXP_FPS    = 30;
const A4         = 297 / 210;
```

```css
:root{
  --green:#006a4e;   /* flag green */
  --red:#e0273a;     /* flag red   */
  --orange:#f7941d;  /* Uprint     */
  --paper:#f4f0e6;   /* stock      */
}
```

| Want to… | Touch |
| --- | --- |
| Change the code | `CODE` + the hint in `#otpCard` |
| Rebrand | `:root` colours, wordmark strings |
| Swap the photograph | `buildPhoto()` — or paint your own into the `photo` canvas |
| Rewrite the printed page | strings inside `drawPage()` |
| Change pacing | `PRINT_DUR`, `REVEAL_DUR` |

---

## Accessibility & care

- Full keyboard flow, `aria-live` status, labelled controls, visible focus rings.
- Hidden sections are `inert` and out of the tab order.
- `prefers-reduced-motion` disables shake, jitter and heavy confetti.
- Styled scrollbars wherever a panel can overflow — the keypad is never silently clipped.
- Bengali numerals throughout; both `161971` and `১৬১৯৭১` accepted.

## Honest notes

- The "OTP" is a playful unlock, **not authentication** — nothing is verified server-side.
- The finale melody is an **original synthesized motif**, not the national anthem.
- Real-time fallback recording pauses if the tab is backgrounded (browser throttling).
- First load needs network for fonts; the experience itself is fully offline.

---

## Roadmap

- [ ] Optional photo upload for the printed page
- [ ] MP4 (H.264) export for wider iOS sharing
- [ ] Permalink that pre-fills the code
- [ ] QR footer linking back to uprintbd.com
- [ ] `docs/screenshot.png` + social preview

PRs welcome. One rule: **stay dependency-free and single-file.** That constraint is the craft.

---

## License

Code — **MIT**, see [`LICENSE`](LICENSE).
The **Uprint** name, logo and wordmark are © Uprint; swap them for your own brand if you fork commercially.

---

<div align="center">

Built by **[Sohan](https://github.com/MSSohan)** for **[Uprint](https://uprintbd.com)** · Chattogram, Bangladesh 🇧🇩

*১৬ ডিসেম্বর ১৯৭১ — পতাকা উঠেছিল, মাথা উঁচু হয়েছিল।*
**প্রতিটি স্মৃতি থাকুক চিরসবুজ।**

⭐ If this made you feel something, star the repo — it helps others find it.

</div>
