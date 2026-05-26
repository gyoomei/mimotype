# ✨ MiMoType

### Kinetic Typography Animator — Powered by Xiaomi MiMo V2.5

Transform any text into stunning animated typography. 12 professional animation effects, live preview, customizable settings, and instant HTML/CSS code export. Zero dependencies, zero API keys — pure browser animation engine.

[![Live Demo](https://img.shields.io/badge/Live-Demo-000?style=for-the-badge&logo=github)](https://gyoomei.github.io/mimotype/)
[![Try Now](https://img.shields.io/badge/Try-Now-6366f1?style=for-the-badge&logo=googlechrome)](https://gyoomei.github.io/mimotype/)
[![AI](https://img.shields.io/badge/AI-Xiaomi%20MiMo%20V2.5-f97316?style=for-the-badge)](https://mimo.xiaomi.com)
[![Animations](https://img.shields.io/badge/Animations-12-8b5cf6?style=for-the-badge)](#core-features)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 📖 The Problem

Creating animated typography for websites, presentations, and social media typically requires heavy libraries like GSAP, After Effects, or complex CSS frameworks. Designers spend hours writing keyframe code for simple text effects. Developers copy-paste animation snippets from Stack Overflow and spend more time customizing than building.

There's no lightweight, visual tool that lets you **see the animation instantly** and **export clean, dependency-free code** you can drop into any project.

## ✨ How it works

```
You type:     "Hello World"
You pick:     Wave animation, 800ms duration, 50ms stagger
You see:      Letters ripple in a smooth wave, one by one
You export:   Clean HTML + CSS — paste anywhere, no libraries needed
```

**That's the entire UX** — type, pick, preview, export.

## 🎯 Core Features

| Capability | Detail |
|---|---|
| 12 Animation Effects | Wave, Bounce, Scramble, Glitch, Typewriter, Slide Up, Slide Left, Rotate, Flip, Scale, Shake, Cascade |
| Live Preview | Real-time character-by-character animation with instant replay |
| Duration Control | 200ms to 3000ms with 100ms precision |
| Stagger Delay | 0ms to 200ms per-character delay for sequential effects |
| Font Size Slider | 16px to 96px fluid scaling |
| Color Picker | 8 preset colors + custom hex picker |
| Loop Mode | Toggle continuous animation loop |
| Code Export | One-click HTML + CSS export with copy button |
| Cycle All | Auto-play through all 12 animations sequentially |
| Random Mode | Pick a random animation with one click |
| Dark/Light Theme | Toggle between themes, preference saved |
| Zero Dependencies | Pure HTML + CSS + JavaScript, no libraries |

## 🏗️ Architecture

```
┌──────────────────────────────────────────────┐
│  Text Input → Animation Engine → Live Preview │
│       ↓            ↓                ↓         │
│  Settings     Keyframe CSS      Code Export    │
└──────────────────────────────────────────────┘
```

## 💡 Architecture Decisions

**Why single HTML?** Typography animation is a visual tool — it needs to load instantly and work offline. A single file means zero build step, zero CDN dependency, and zero failure mode. Open the file in any browser and it works.

**Why client-side only?** Animation is inherently a client-side task. CSS keyframes run on the GPU, not the server. There's nothing to compute server-side — the browser IS the animation engine.

**Why no GSAP/Framer Motion?** The goal is to export CLEAN, standalone code that anyone can paste into their project. Heavy animation libraries defeat the purpose. Pure CSS keyframes work everywhere, load instantly, and need zero configuration.

## 🧪 Try these examples

| Input | Animation | Effect |
|---|---|---|
| `Hello World` | Wave | Classic ripple effect |
| `Welcome` | Bounce | Playful drop with squash |
| `ERROR` | Glitch | Digital distortion vibe |
| `Loading...` | Typewriter | Sequential reveal |
| `MI MO` | Cascade | Waterfall entrance |

## 🛠️ Stack

- **Frontend:** Vanilla JavaScript, single HTML file (~25KB)
- **Fonts:** [Sora](https://fonts.google.com/specimen/Sora) (display) + [Nunito](https://fonts.google.com/specimen/Nunito) (body) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (code)
- **Animations:** Pure CSS @keyframes with JS orchestration
- **Storage:** localStorage for theme preference
- **Hosting:** GitHub Pages (zero infra cost)

## 🚀 Quick Start

```bash
git clone https://github.com/gyoomei/mimotype.git
cd mimotype
open index.html
# Or serve locally:
python3 -m http.server 8080
```

## 📄 License

MIT — use freely in personal and commercial projects.

**Built with 🧠 [Xiaomi MiMo V2.5](https://mimo.xiaomi.com) · Submitted to [MiMo 100T program](https://mimo.xiaomi.com)**
