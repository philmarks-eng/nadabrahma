🎵 Yidaki Tones · Philip F Marks
A single-file, browser-based audio visualiser and sound-healing tool that analyses live audio, microphone input, uploaded files, or YouTube streams and renders real-time frequency, chakra, and harmonic data as an immersive visual experience.
---
✨ Features
Audio Sources
Microphone — live input with real-time pitch detection
File upload — local audio files played and analysed in-browser
YouTube — stream audio directly from a YouTube URL
Demo mode — built-in demonstration tones to explore the interface without a microphone
Frequency Analysis & Visualisation
Full-spectrum FFT visualiser rendered on a `<canvas>` element
Spectrogram overlay — scrolling frequency-over-time view
Piano roll — scrolling MIDI-style note display
Floating note tokens — animated note names that rise from detected pitches
Real-time chakra column showing which energy centre corresponds to the current frequency
Immersive Room mode — full-screen, chrome-free visual experience
Note Display Modes
Mode	Description
Sanskrit / Sargam	Sa Re Ga Ma Pa Dha Ni
Western	C4, D#3, etc.
Piano Roll	Scrolling bar-graph overlay
Frequency Frameworks
Switch between multiple tuning and interpretation systems from the toolbar:
System	Details
Piano 440	Standard Western equal temperament, A = 440 Hz
Piano 432	Alternative tuning, A = 432 Hz
Sanskrit	432 Hz base with Sargam note names
Schumann	Earth resonance, root at 7.83 Hz
Solfeggio	Sacred frequencies 174 – 963 Hz
Brainwave	δ / θ / α / β / γ bands
Wu Xing (五行)	Five-element Chinese system
Pitch Detector
A dedicated overlay displays:
Large note name (e.g. A, C#)
Exact frequency in Hz
Sargam equivalent
Cents deviation from true pitch (tuner needle)
Associated chakra with colour coding
Octave indicator dots
Research Panel
Contextual information panel that surfaces tuning theory, frequency meanings, and reference data for the currently detected note or selected frequency.
Recording
Record the session to a local audio file
Clean recording mode — hides all UI chrome during capture, showing only the canvas visualisation; a pulsing STOP pill is the only control visible
Screenshot — captures the current canvas state as an image
Voice message — record a short voice clip
Categories & Search
The splash screen organises the built-in tone library into browsable categories (Vedic, Body, Sound, Cosmos, Ancient) with a live search bar and count badges.
---
🚀 Getting Started
No build step or server required. This is a single self-contained HTML file.
```bash
# Clone or download the repository
git clone https://github.com/your-username/yidaki-tones.git
cd yidaki-tones

# Open directly in your browser
open index.html
# or
npx serve .
```
> **Microphone access** — the browser will ask for permission the first time you use live input. Use HTTPS or `localhost` for mic access in Chrome and Firefox.
---
🛠 Technical Overview
Aspect	Detail
Stack	Vanilla HTML · CSS · JavaScript — zero dependencies, zero build tools
Audio engine	Web Audio API (`AudioContext`, `AnalyserNode`)
Rendering	HTML5 `<canvas>` (2D context)
Pitch detection	Custom autocorrelation / FFT peak picking
Fonts	Cormorant Garamond (Google Fonts), Georgia fallback
Mobile	Fully responsive; touch events handled; PWA meta tags included
---
📱 Mobile Support
The interface is optimised for mobile browsers with:
Fluid `clamp()`-based typography and spacing
`viewport-fit=cover` for notched devices
`touch-action: manipulation` on interactive elements
Collapsing layouts for screens narrower than 600 px
---
🎨 Theming
Background brightness is controlled by a slider (`onBgSlider()`) that toggles a `--nb-t` CSS custom property between dark (`0`) and light (`1`) modes. All colours are expressed as `rgba()` values so opacity-based layering works consistently across themes.
---
📄 License
Add your licence here (e.g. MIT, CC BY-NC, All Rights Reserved).
---
👤 Author
Philip F Marks  
Yidaki Tones
