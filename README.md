# 🪔 Universal Vedic & Corporate Festive Greeting Card Platform
An interactive, serverless web application for creating, sharing, and receiving personalized festive cards and corporate brand greetings featuring 3D envelope unsealing, procedural Web Audio harmonics, HTML5 Canvas particle physics, high-resolution poster generation, and native omnichannel sharing.

---

## 🌟 Overview & Unique Selling Proposition (USP)

### **Description**
A lightweight, zero-dependency, single-file web platform designed to create bespoke cultural and corporate greeting experiences across Pan-Indian festivals and universal celebrations (Diwali, Chhath Puja, Navratri, Makar Sankranti, Guru Purnima, Holi, Christmas, Eid, and more).

### **Unique Selling Proposition (USP)**
* **100% Stateless & Serverless:** Zero backend databases or API costs. The entire card state—including corporate branding, custom bilingual verses, recipient configurations, and reciprocal reply threads—is serialized directly into URL query parameters.
* **Corporate & Brand Greeting Suite:** Dedicated business branding module allowing organizations to register brand names, slogans, and website CTAs, dynamically embedded across the 3D envelope, card overlay, and exported media.
* **Categorized Vedic Engine & Custom Bilingual Input:** Rich categorized database of authentic scriptures (Wisdom, Prosperity, Devotion, Family, General) alongside a custom bilingual editor supporting Devanagari Hindi and English typing.
* **Procedural Web Audio Engine:** Synthesizes realistic Indian temple bells, sitar arpeggios, and meditative tanpura drones mathematically via browser oscillators—requiring zero external `.mp3` dependencies.
* **Omnichannel Sharing & Export:** Integrated native system sharing (`navigator.share`), WhatsApp, Telegram, Email, client-side QR codes, and instant 1080x1920 high-res PNG poster export.
* **Bidirectional Reciprocal Architecture:** Allows recipients to respond back via instant messaging or generate an embedded response card link with text-to-speech voice blessings.

---

## 🔄 Bidirectional Communication Loop

```text
[Sender / Brand Configures Card] ──► Generates Link ──► [Recipient Opens 3D Envelope]
                                                                  │
                                                       Clicks "💌 Send Reply"
                                                                  │
                           ┌──────────────────────────────────────┴──────────────────────────────────────┐
                           ▼                                                                             ▼
                📱 "Reply via WhatsApp/Telegram"                                         🔗 "Generate Reply Card Link"
       Dispatches pre-filled message directly to sender.                       Compiles reciprocal response link with embedded
                                                                              `&b=` and `&rb=` parameters for a two-way card view
---


---

## 🗺️ Implementation Plan & Architecture

## 🗺️ System Architecture & Workflow

┌───────────────────────────────────────┐
│       Step 1: Configuration Studio    │  <-- Dual-mode UI (Personal vs Corporate)
│  (Brand, Occasion, Recipient, Verse)  │      Categorized Vedic engine & bilingual custom verse editor
└───────────────────┬───────────────────┘
                    │ Click "Preview & Open Card" / Hydrate URL
                    ▼
┌───────────────────────────────────────┐
│       Step 2: 3D Envelope Screen      │  <-- Standalone 3D Envelope with dynamic stamps,
│         (Interactive Trigger)         │      parallactic lighting & procedural chime
└───────────────────┬───────────────────┘
                    │ Click Envelope
                    ▼
┌───────────────────────────────────────┐
│     Step 3: Unsealing & Card View     │  <-- Y-Axis Flip -> Wax Seal Fade -> Flap Open ->
│      (VFX & Atmospheric Canvas)       │      Sitar strum -> Typewriter text hydration
└───────────────────┬───────────────────┘
                    │ Typewriter Complete
                    ▼
┌───────────────────────────────────────┐
│       Step 4: Action & Sharing        │  <-- 🖼️ Save Poster (PNG) | 📤 Share | 📱 QR Code
│         (Export & Reciprocal Reply)   │      💌 Send Reply Back (Voice / WhatsApp / Link)
└───────────────────────────────────────┘
```

### **Execution Phases:**

1. **State Hydration Phase:** On initial page load, `window.location.search` is parsed via `URLSearchParams`. If URL parameters exist (such as recipient tags, custom corporate branding, or reply payloads), the app bypasses Step 1 (Creation Form) and mounts Step 2 (Interactive 3D Envelope) directly with pre-loaded state.
2. **Procedural Particle & Physics Render Engine:** Runs a continuous 60 FPS `requestAnimationFrame` loop calculating vector displacement, cursor repulsion, and gyroscopic device parallax for festival-specific particles (rose petals, glowing embers, gulal powder, snowflakes):

$$\vec{r}(t+1) = \vec{r}(t) + \vec{v}(t) + \vec{F}_{\text{repel}}(\vec{r}_{\text{cursor}})$$

3. **Procedural Web Audio Synthesis:** Intercepts user interaction events to mathematically synthesize authentic Indian temple bell chimes, D-major Sitar arpeggios, and continuous meditative Tanpura drones using native Web Audio API oscillators and gain envelopes without external asset requests.
4. **Stateless Link Serialization Phase:** Card share links and reply links are compiled dynamically into clean URL query strings, copied via the Clipboard API, rendered into instant client-side QR codes via `QRCode.js`, or dispatched via deep-links (`whatsapp://`, Telegram, and `mailto:`).

---

## ✨ Core Features

* **3D Interactive Unsealing:** Real-time CSS 3D Y-axis flip and wax-seal unsealing sequence with procedural sitar arpeggio triggers.
* **Corporate & Brand Mode:** Enables businesses to register their brand name, custom slogan, and website CTA, embedding corporate identity across the card, envelope, and exported media.
* **Pan-Indian Traditional Festival Registry:** Full visual themes, stamps, and color palettes spanning Diwali, Chhath Puja, Navratri, Makar Sankranti, Guru Purnima, Holi, Onam, Ram Navami, Christmas, Eid, and more.
* **Categorized Vedic Shloka Engine:** Categorized scriptural repository covering *Wisdom*, *Prosperity*, *Devotion*, *Family Reverence*, and *Universal Peace*.
* **Custom Bilingual Verse Editor:** Allows users and corporate teams to input custom verses in Hindi (Devanagari) or English with optional transliteration and contextual meanings.
* **Interactive Shloka Decoder:** Clickable Sanskrit shlokas that open a glassmorphic modal detailing English meanings, transliteration, and cultural significance.
* **Procedural Sound Engine:** Web Audio API synthesis for temple bell chimes, unsealing sitar strums, and meditative tanpura drones.
* **High-Res Poster Generation:** Pure client-side Canvas-to-PNG exporter rendering 1080x1920 high-fidelity posters formatted for Instagram Stories and WhatsApp Statuses.
* **Client-Side QR Code Integration:** Instant QR generation for scanning cards directly across mobile devices.
* **Bidirectional Response System:** Allows recipients to respond back via instant messaging or generate an embedded response card link with text-to-speech voice blessings.
* **PWA & Offline Ready:** Inline Service Worker integration providing offline access.

---

## 🛠️ Technologies Used

| Layer | Technology | Description |
| --- | --- | --- |
| **Structure & Logic** | HTML5 / Vanilla JavaScript (ES6+) | Stateless URL parameter parsing (`URLSearchParams`), DOM management, PWA Service Worker |
| **Graphics & Physics** | HTML5 Canvas 2D API | Custom vector particle physics, cursor repulsion, procedural Diya rendering, PNG poster generator |
| **Styling & 3D Motion** | CSS3 & Modern Glassmorphism | `backdrop-filter`, 3D Perspective Transforms (`preserve-3d`), Keyframes, Gyroscope Parallax |
| **Procedural Audio** | Web Audio API | Client-side mathematical audio synthesis (Sitar strum, Tanpura drone, Bell chime) |
| **Speech Synthesis** | Web Speech API (`speechSynthesis`) | Client-side Text-To-Speech voice blessings |
| **Utilities & Export** | Canvas `toDataURL` & QRCode.js | High-resolution PNG poster downloads and QR code rendering |

---

## 📋 Prompt Engineering History

This project was iteratively engineered using AI prompt refinement:

1. **Initial Concept:** *"Create an interactive HTML5 Canvas greeting card for Guru Purnima with flickering diyas, rising smoke, floating petals, and Sanskrit shlokas."*
2. **Interactive Envelope Flow:** *"Add a 3D envelope setup screen where the envelope turns by side flip and unseals to reveal the greeting text."*
3. **Multi-Occasion & Personalization:** *"Expand recipient options to include Teachers, Mom, Dad, Parents, and Best Friends, with dropdown preset messages."*
4. **Shloka Meaning Integration:** *"Make Sanskrit shlokas interactive so clicking them displays a modal with English meanings."*
5. **UI & Theme Separation:** *"Separate form filling from the card view. Give form filling a modern white/light Gemini-style mesh gradient background, while preserving the warm sunset background for the card animation."*
6. **Dynamic Shloka & Custom Recipient Mapping:** *"Map shlokas dynamically to recipients and festivals, add custom recipient titles, and implement dynamic WhatsApp reply links."*
7. **Omnichannel & Audio Immersion:** *"Add procedural Web Audio chimes/tanpura drone, gyroscope parallax, client-side QR codes, and 1080x1920 PNG poster downloads."*
8. **Corporate Branding & Custom Shloka Engine:** *"Add a Corporate/Brand greeting mode with logo/slogan/CTA, expand festival registry across Pan-Indian celebrations, categorize shlokas, and allow custom bilingual verse typing (Hindi/English)."*

---

## 💻 Local Setup & Usage

1. **Clone the repository:**
```bash
git clone [https://github.com/ChahatModi18/interactive-greeting-card.git](https://github.com/ChahatModi18/interactive-greeting-card.git)
