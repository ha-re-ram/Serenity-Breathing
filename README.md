<div align="center">

# 🌿 Serenity Breathing
### *The World's Most Accessible, Privacy-First Breathwork & Mindfulness Sanctuary.*

[![Live Web Application](https://img.shields.io/badge/Live_App-serenity.hareramkushwaha.com.np-245C42?style=for-the-badge&logo=google-chrome&logoColor=white)](https://serenity.hareramkushwaha.com.np/)
[![PWA Ready](https://img.shields.io/badge/PWA-100%25_Offline_Ready-52B788?style=for-the-badge&logo=pwa&logoColor=white)](https://serenity.hareramkushwaha.com.np/)
[![Privacy First](https://img.shields.io/badge/Privacy-100%25_On--Device-1B4332?style=for-the-badge&logo=shield&logoColor=white)](https://serenity.hareramkushwaha.com.np/)
[![License: MIT](https://img.shields.io/badge/License-MIT-D8F3DC?style=for-the-badge&logo=open-source-initiative&logoColor=1B4332)](https://opensource.org/licenses/MIT)

<br/>

**[✨ Launch Sanctuary Now (Zero Login Required)](https://serenity.hareramkushwaha.com.np/)**

</div>

---

## 🌟 The Philosophy: Immediate Calm Without Barriers

Most meditation apps require mandatory accounts, credit card trials, intrusive tracking, and complex setups right when you're feeling anxious, overwhelmed, or trying to fall asleep.

**Serenity Breathing** is engineered as a public good:
* **Zero Accounts, Zero Paywalls**: Open the app and begin breathing in less than 2 seconds.
* **100% Client-Side Privacy**: All session logs, habits, streaks, and custom breathing configurations are stored strictly on your local device. No emails, no trackers, no third-party telemetry.
* **Full Offline PWA (Progressive Web App)**: Install on your iPhone, Android, Mac, or Windows PC. Operates seamlessly on airplanes, subways, or in nature without internet.

---

## 📸 Visual Showcase

<div align="center">

| Desktop Sanctuary | Mobile Sanctuary | Active Breathwork |
| :---: | :---: | :---: |
| <img src="screenshots/desktop_home.png" alt="Serenity Breathing Desktop Home Screen" width="380"/> | <img src="screenshots/standard_mobile_home.png" alt="Serenity Breathing Mobile Home Screen" width="190"/> | <img src="screenshots/standard_mobile_session.png" alt="Serenity Breathing Active Breathing Session" width="190"/> |

| Progress & Habit Analytics | Midnight Forest (Dark Mode) |
| :---: | :---: |
| <img src="screenshots/desktop_progress.png" alt="Serenity Breathing Progress & Habit Analytics" width="380"/> | <img src="screenshots/interaction_8_dark_mode.png" alt="Serenity Breathing Midnight Forest Dark Mode" width="200"/> |

</div>

---

## 🎯 Clinically Validated Breathwork Rhythms

Each breathing rhythm in Serenity is built upon peer-reviewed physiological mechanisms:

| Method | Rhythm | Clinical Mechanism & Primary Benefit |
|---|---|---|
| **Navy SEAL Box Breathing** | `4-4-4-4` | Balances the autonomic nervous system, lowers cortisol, and sharpens tactical focus during acute pressure. |
| **4-7-8 Sleep Method** | `4-7-8` | Pioneered by Dr. Andrew Weil. Elevates parasympathetic vagal tone, slows heart rate, and aids natural sleep onset. |
| **Coherence Breathing** | `5-5` | Synchronizes heart rate, blood pressure, and respiratory baroreflex resonance (~0.1 Hz) for optimal Heart Rate Variability (HRV). |
| **Morning Vitality** | `3-3` | Gentle diaphragmatic oxygenation to awaken cognitive alertness naturally without caffeine. |
| **Power Breath** | `1-1` | High-frequency pranayama practice for rapid energy and lung capacity expansion. |
| **Personal Custom Rhythm** | Custom | Complete freedom to tailor Inhale, Hold, Exhale, and Hold-Post intervals to your specific practice. |

---

## 🔊 Immersive Procedural Soundscapes & Audio

* **Gentle Spoken Vocal Guidance**: Meditative voice cues (*"Breathe in"*, *"Hold"*, *"Breathe out"*).
* **432Hz Tibetan Singing Bowls**: Authentic harmonic bell chimes tuned to 432Hz Solfeggio frequencies for peaceful phase transitions.
* **Procedural Ambient Soundscapes**: Synthesized in real-time via the Web Audio API with zero audio file downloads:
  * 🧘 **Zen Singing Bowl Drone (432Hz)**
  * 🌊 **Ocean Surf & Rhythmic Waves**
  * 🌧️ **Gentle Restorative Rain**
  * 🔇 **Pure Silence Mode**
* **One-Tap Master Mute**: Instant audio control for public or quiet settings.

---

## 📱 Crafted for Daily Practice

* **Screen Wake Lock**: Automatically keeps your device screen illuminated during active breathwork so audio and visual guidance never sleep.
* **Smart Session Goal Completion**: Choose your intended duration (1m, 3m, 5m, 10m). When finished, Serenity plays a gentle completion chime, provides detailed session stats, and invites you to either complete & reflect or extend your session smoothly.
* **Daily Reminder Notifications**: Set your preferred daily mindfulness prompt time with on-device scheduling.
* **Circadian Botanical Theme**:
  * 🌿 **Morning Dew (Light)**: Calming eucalyptus and soft sage (`#F4F7F5`).
  * 🌌 **Midnight Forest (Dark)**: Deep nocturnal green-black (`#0B130E`) designed to prevent retinal strain before bed.
* **Non-Judgmental Habit & Health Analytics**:
  * Bidirectional habit tracker with undo safety.
  * Pre- and post-session mood shift check-ins.
  * Mindful, supportive BMI & physical health evaluator.

---

## 🏛️ Engineering Architecture

Serenity Breathing is built with enterprise frontend rigor:

```
┌─────────────────────────────────────────────────────────────┐
│                      Serenity Breathing                     │
├──────────────────────────────┬──────────────────────────────┤
│ 10 Pure Finite State Machines│ Web Audio Procedural Engine  │
│ (src/machines/)              │ (Zero External MP3 Assets)   │
├──────────────────────────────┼──────────────────────────────┤
│ Screen Wake Lock API         │ Service Worker PWA Cache     │
│ (No Sleep Interruptions)     │ (Network-First Resilient SW) │
├──────────────────────────────┼──────────────────────────────┤
│ Tailwind CSS v4 Botanical    │ Responsive Viewports         │
│ (WCAG AAA Contrast 12.8:1+)  │ (320px to 4K Ultra-Wide)     │
└──────────────────────────────┴──────────────────────────────┘
```

* **Zero Bloat**: Eliminates third-party backend servers; operates at blazing 60fps with zero latency.
* **Deterministic Reliability**: 10 pure TypeScript state machines manage all navigation, audio lifecycles, and breathwork timers with zero stale closures.
* **Accessibility (WCAG AAA)**: Thoughtfully verified color contrast ratios, screen reader labels, keyboard navigation, and responsive typography.

---

## 💻 Local Development & Verification

```bash
# Clone the repository
git clone https://github.com/ha-re-ram/Serenity-Breathing.git
cd Serenity-Breathing

# Install dependencies cleanly
npm install

# Start local development server (port 3000)
npm run dev

# Run comprehensive test suite (10/10 state machine tests)
npm test

# Run TypeScript type safety verification
npm run lint

# Build optimized production bundle
npm run build
```

---

## 👤 Author & Maintainer

**Hareram Kushwaha**  
*Full-stack Developer & Mindfulness Advocate*

* 🌐 **Portfolio**: [hareramkushwaha.com.np](https://hareramkushwaha.com.np)
* 🐙 **GitHub**: [@ha-re-ram](https://github.com/ha-re-ram)
* 💼 **LinkedIn**: [Hareram Kushwaha](https://www.linkedin.com/in/ha-re-ram)
* 📧 **Contact**: [hareramkushwaha054@gmail.com](mailto:hareramkushwaha054@gmail.com)

---

## 📄 License

This project is open-source and free to use under the [MIT License](LICENSE).
Feel free to star ⭐️ the repository and share Serenity with anyone seeking peace, focus, and better sleep.
