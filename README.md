# 🪔 Interactive Festival & Greeting Card Platform
An interactive, serverless web application for creating and sending custom festival & greeting cards featuring 3D envelope unsealing, HTML5 Canvas particle physics, and native WhatsApp sharing.

---

## 🌟 Overview & Unique Selling Proposition (USP)

### **Description**
A lightweight, zero-dependency web application designed to create personalized, interactive greeting experiences for cultural festivals and special occasions (Guru Purnima, Teacher's Day, Diwali, and New Year).

### **Unique Selling Proposition (USP)**
* **Zero-Database Backend:** Completely stateless. All card configurations, sender details, custom messages, and recipient replies are serialized directly into URL parameters.
* **Interactive Sanskrit Decoder:** Connects traditional culture with modern web design by offering interactive, category-mapped Sanskrit shlokas with instant English decoders.
* **Dual Aesthetics:** Features a modern, Gemini-inspired bright mesh glassmorphism form for card creation, transitioning seamlessly into a warm, atmospheric 60 FPS HTML5 Canvas scene upon unsealing.
* **Bidirectional Response System:** Allows recipients to respond back directly via pre-filled WhatsApp payloads or generate a dynamic response card link with text-to-speech voice blessings.

---

## 🔄 Bidirectional Communication Loop

The application supports a complete bidirectional interaction loop between the sender and the recipient:

```text
[Sender Creates Card] ──► Generates Link ──► [Recipient Opens Envelope]
                                                         │
                                               Clicks "💌 Reply Back"
                                                         │
                        ┌────────────────────────────────┴────────────────────────────────┐
                        ▼                                                                 ▼
             📱 "Reply via WhatsApp"                                           🔗 "Share Card Link Back"
     Opens WhatsApp with pre-filled text                                 Generates customized response link with 
     sent back directly to the sender.                                  `&blessing=` parameter for the sender to open.

```
---

## 🗺️ Implementation Plan & Architecture

```text
┌───────────────────────────────┐
│     Step 1: Setup Screen      │  <-- Light Gemini Glassmorphism UI
│  (Occasion, Recipient, Msg)   │      Dynamically populates category-mapped shlokas
└───────────────┬───────────────┘
                │ Click "Generate & View" / Hydrate URL
                ▼
┌───────────────────────────────┐
│     Step 2: 3D Envelope       │  <-- Standalone 3D Envelope over
│     (Interactive Trigger)     │      Warm Festive Canvas Scene
└───────────────┬───────────────┘
                │ Click Envelope
                ▼
┌───────────────────────────────┐
│  Step 3: Unsealing Animation  │  <-- Y-Axis 3D Flip -> Wax Seal Fade ->
│   & Canvas Text Typewriter    │      Flap Open -> Text Hydration & Typewriter
└───────────────┬───────────────┘
                │ Typewriter Complete
                ▼
┌───────────────────────────────┐
│    Step 4: Action Options     │  <-- Reply Back (Voice/WhatsApp Link) OR
│   (Reply or Create New Card)  │      Reset & Create New Card
└───────────────────────────────┘

```

### **Execution Phases:**

1. **State Hydration Phase:** On initial page load, `window.location.search` is parsed. If URL parameters exist, the app bypasses Step 1 and directly mounts Step 2 (Interactive Envelope).
2. **Procedural Particle Render Engine:** Runs a continuous 60 FPS `requestAnimationFrame` loop calculating vector physics for floating rose petals, flickering Diya flames, rising incense smoke, twinkling star dust, and click-triggered fireworks:

$$\vec{r}(t+1) = \vec{r}(t) + \vec{v}(t)$$


3. **Stateless Link Serialization Phase:** Card share links and reply links are compiled dynamically using `URLSearchParams` and copied via the native Clipboard API or dispatched to `whatsapp://` deep-links.

---
## ✨ Core Features

* **3D Interactive Unsealing:** Real-time CSS 3D Y-axis flip and wax-seal unsealing sequence revealing the card beneath.
* **Procedural Canvas Particle Engine:** Custom Object-Oriented Canvas physics rendering floating rose petals, flickering Diya flames, rising incense smoke, twinkling star dust, and interactive click fireworks.
* **Dynamic Recipient & Festival Shloka Library:** Contextual Sanskrit shlokas dynamically populated based on the chosen recipient category (Teacher, Mother, Father, Parents, Friend, Sibling, Mentor, Custom) and occasion (Guru Purnima, Teacher's Day, Diwali, New Year).
* **Interactive Shloka Decoder:** Clickable Sanskrit shlokas that open a glassmorphic modal detailing English meanings and cultural significance.
* **Custom Recipient Flexibility:** Supports a custom title/salutation input field for non-standard roles or personal titles.
* **Web Speech Integration:** Allows recipients to listen to voice blessings powered by the native Web Speech API (`window.speechSynthesis`).
---

## 🛠️ Technologies Used

| Layer | Technology | Description |
| --- | --- | --- |
| **Structure & Logic** | HTML5 / JavaScript (ES6+) | Native DOM, URL state parsing (`URLSearchParams`), Event Listeners |
| **Graphics & Physics** | HTML5 Canvas 2D API | Custom OOP Vector Particle Engine (`requestAnimationFrame`) |
| **Styling & Motion** | CSS3 & Modern Glassmorphism | `backdrop-filter`, 3D Transforms (`preserve-3d`), CSS Keyframes |
| **Audio / Speech** | Web Speech API | Client-Side Text-To-Speech synthesis for voice blessings |
| **Sharing & Link Sync** | Clipboard API & URI Protocol | Native clipboard management & `whatsapp://` deep-linking |

---

## 📋 Prompt Engineering History

This project was iteratively engineered using AI prompt refinement:

1. **Initial Concept:** *"Create an interactive HTML5 Canvas greeting card for Guru Purnima with flickering diyas, rising smoke, floating petals, and Sanskrit shlokas."*
2. **Interactive Envelope Flow:** *"Add a 3D envelope setup screen where the envelope turns by side flip and unseals to reveal the greeting text."*
3. **Multi-Occasion & Personalization:** *"Expand recipient options to include Teachers, Mom, Dad, Parents, and Best Friends, with dropdown preset messages."*
4. **Shloka Meaning Integration:** *"Make Sanskrit shlokas interactive so clicking them displays a modal with English meanings."*
5. **UI & Theme Separation:** *"Separate form filling from the card view. Give form filling a modern white/light Gemini-style mesh gradient background, while preserving the warm sunset background for the card animation."*
6. **Dynamic Shloka & Custom Recipient Mapping:** *"Map shlokas dynamically to recipients and festivals, add custom recipient titles, and implement dynamic WhatsApp reply links."*

---

## 💻 Local Setup & Usage

1. **Clone the repository:**
```bash
git clone https://github.com/ChahatModi18/interactive-greeting-card.git
```
2. **Navigate into the directory:**
```bash
cd interactive-greeting-card
```
3. **Run locally:**
Simply open `index.html` in any modern web browser (Google Chrome, Safari, Firefox, Edge). No build tools, Node modules, or local servers required!

---

## 🌐 Live Application Link

You can access the live application hosted on GitHub Pages here:

👉 **[Interactive Greeting Card App](https://www.google.com/search?q=https://ChahatModi18.github.io/interactive-greeting-card/)**

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
