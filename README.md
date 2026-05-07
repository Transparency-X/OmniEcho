# 🔊 OmniEcho 
**The ultra-resilient, time-agnostic audio beacon framework.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![Version](https://img.shields.io/badge/version-1.0.0-alpha-orange.svg)]()

## 📖 Overview
**OmniEcho** is an open-source Data-Over-Audio (DoA) and acoustic watermarking toolkit. It is specifically designed to create self-contained sound beacons that can be broadcasted and successfully identified even if the audio is **partially recorded, repeatedly relayed (speaker-to-microphone), heavily compressed, or time-shifted by days or years.**

Instead of relying on absolute timestamps or clean digital transfers, OmniEcho relies on asynchronous detection, continuous cyclic payloads, and extreme forward error correction. If a microphone catches just a few seconds of an OmniEcho beacon, it will extract the payload perfectly.

---

## ✨ Core Resilience Features
How OmniEcho guarantees survival across time, relays, and partial captures:

*   **Asynchronous Sync Words:** Every payload starts with a mathematical "preamble." The decoder looks for this sequence in the audio stream, meaning it doesn't matter if the recording started a second, an hour, or a year after broadcast.
*   **Cyclic Payload Streams:** Data is transmitted in endless loops (`[SYNC][DATA][FEC] -> [SYNC][DATA][FEC]`). Any random recording slightly longer than a single frame guarantees a 100% data capture.
*   **Forward Error Correction (FEC):** Utilizes Reed-Solomon encoding to automatically reconstruct missing audio data destroyed by doors slamming, background chatter, or transmission static.
*   **"Analog Hole" Immunity:** Survives being played from a cheap speaker and recorded by a cheap microphone across a busy room.

---

## 🎛️ Transmission Modes (Options, Benefits & Drawbacks)

OmniEcho supports four distinct beaconing architectures. You can choose the mode that best fits your environment.

### 1. Near-Ultrasonic Data-Over-Audio (18kHz - 20kHz)
Encodes data in the highest frequency bands of consumer audio hardware.
*   **✅ Benefits:** Completely inaudible to most humans. Does not disrupt the environment. Perfect for museum exhibits, retail tracking, or silent device pairing.
*   **❌ Drawbacks:** Easily destroyed by audio compression. If the sound is relayed over a VoIP call (Zoom, Teams) or a standard phone line, frequencies above 8kHz are stripped out, destroying the beacon.

### 2. Spread-Spectrum Audio Watermarking (Steganography)
Hides the beacon data inside the background noise of an existing audio track (like music or speech) using phase coding and spread-spectrum techniques.
*   **✅ Benefits:** Highly robust. Because it occupies the mid-range audible frequencies, it easily survives MP3 compression, radio broadcasting, YouTube uploads, and VoIP relays. Completely invisible to the listener.
*   **❌ Drawbacks:** Computationally expensive to encode and decode. Requires a "carrier" audio track (you cannot broadcast it silently in an empty room without it sounding like static). 

### 3. Audible Modulation (FSK / DTMF Tones)
Converts the beacon into audible electronic chirps, melodic chimes, or modem-like static.
*   **✅ Benefits:** The most indestructible method. Can survive extreme distortion, low-fidelity two-way radios (walkie-talkies), heavy echoes, and severe background noise.
*   **❌ Drawbacks:** Highly audible and potentially annoying to humans. Best reserved for industrial environments, emergency beacons, or brief digital handshakes.

### 4. Passive Acoustic Fingerprinting (Constellation Matching)
Instead of broadcasting data *inside* the sound, it generates a unique ambient audio loop and relies on the Shazam-style constellation mapping of frequency peaks to identify it.
*   **✅ Benefits:** Zero data limits, highly resilient to volume changes, survives analog relays brilliantly. Does not alter audio quality at all.
*   **❌ Drawbacks:** Requires the decoder to have internet access to look up the "fingerprint" in a central database. Cannot transmit dynamic, changing variables.

---

## 🚀 Roadmap: Future Features

### Phase 1: Core Foundation (Current)
- [x] Integrate basic FSK/PSK audio modulation.
- [x] Implement Reed-Solomon Forward Error Correction.
- [x] Build infinite-loop cyclic packet generator.
- [x] CLI tools for `.wav` file generation and microphone decoding.

### Phase 2: Enhanced Resilience (Q3)
- [ ] **Frequency Hopping Spread Spectrum (FHSS):** Beacons will rapidly change frequencies to defeat room-specific echoes ("multipath fading").
- [ ] **WebAssembly (Wasm) Port:** Allow OmniEcho to encode and decode directly inside web browsers using the Web Audio API without installing software.
- [ ] **VoIP-Optimized Mode:** A specific FSK profile tuned strictly to survive Zoom/Teams noise-cancellation algorithms.

### Phase 3: Stealth & Watermarking (Q4)
- [ ] **Carrier-Track Watermarking:** Upload an MP3 song and have OmniEcho invisibly bake the cyclic beacon into the track.
- [ ] **Machine Learning Noise Rejection:** Implement an AI model trained to isolate OmniEcho frequencies from common real-world noises (wind, traffic, crowds) before passing it to the decoder.

### Phase 4: Mesh & Mobile (Next Year)
- [ ] **Acoustic Mesh Relaying:** Devices that hear a beacon will automatically re-broadcast the beacon, creating an offline, sound-based mesh network.
- [ ] **Native Mobile SDKs:** Highly optimized background listeners for iOS and Android that consume minimal battery while constantly scanning for OmniEcho sync words.

---

## 💻 Getting Started (Pseudo-Code Example)

### Generating a Beacon
```bash
# Generate a near-ultrasonic infinite loop beacon
omniecho encode --mode ultrasonic --payload "BEACON-ID-99" --fec high --loop endless --output beacon.wav

# Bake a hidden beacon into a music track
omniecho watermark --carrier song.mp3 --payload "COPYRIGHT-2026" --output secured_song.wav
```

### Decoding a Beacon
```python
import omniecho

# Start listening on the default microphone
listener = omniecho.Listener(mode='ultrasonic')

print("Listening for beacons... (Can be minutes or days later)")

# The listener automatically handles partial captures, 
# aligns the sync words, and corrects errors.
for beacon in listener.stream():
    print(f"Captured Beacon ID: {beacon.payload}")
    print(f"Signal Quality: {beacon.confidence}%")
    print(f"Errors Corrected: {beacon.fec_blocks_fixed}")
```

---

## 🤝 Contributing
We welcome contributions! Whether you're a DSP (Digital Signal Processing) wizard, a cryptographer, or a front-end developer, check out our `CONTRIBUTING.md` file. 

## ⚖️ License
OmniEcho is released under the MIT License. See `LICENSE` for details.
