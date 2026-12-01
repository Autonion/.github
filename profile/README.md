<h1>
  <img src="../assets/autonion-logo.png" width="28" alt="Autonion" />
  Autonion Ecosystem
</h1>

**Autonion** is a cross-device automation ecosystem bridging your Android device, Desktop OS, and Web Browser. Built on an **Offline-First, Cloud-Enhanced** architecture, core automations, on-device ML, and local inference run directly on your hardware, with optional Cloud API support for heavier reasoning tasks.

## 🚀 Core Components

The ecosystem consists of four main modules that work together:

### 1. 📱 [Automation Companion (Android App)](https://github.com/Autonion/Automation-Companion/blob/master/README.md) · [Google Play](https://play.google.com/store/apps/details?id=com.autonion.automationcompanion)
The mobile app and primary control hub of the ecosystem—running automations on Android 7.0+ without root.
* **Key Features:** Gesture Recording & Playback, 9-node visual **Flow Builder** (with conditional edges and ZIP export), **UI Recognition AI** (YOLOv11s + Accessibility + ML Kit OCR), **Visual Triggers** (native OpenCV template matching & moving-target prediction), **System Context** triggers (location, time, battery, Wi-Fi, app changes with 10 reusable actions), **Omni-Chat** (offline 171-Q&A FAQ, MiniLM NLU routing, RAG, guided walkthroughs), **Semantic Automation** (on-device GGUF/MediaPipe SLMs, local Ollama, or Cloud APIs), **Hardware Remote**, **Debugger**, **Excluded Apps / Banking Mode**, and encrypted **Backup & Restore**.
* **Role:** Runs local Android automations directly and routes natural-language or cross-device commands either on-device or to the Desktop Agent over local Wi-Fi.

### 2. 🖥️ [Autonion-Agent (Desktop Agent)](https://github.com/Autonion/Autonion-Agent/blob/main/README.md)
A Flutter-based desktop application serving as the communication hub for your desktop environment.
* **Key Features:** Zero-config mDNS discovery (`_myautomation._tcp`), local WebSocket server bridge, bi-directional clipboard synchronization, Python-based native OS automation, Hardware Remote execution, and hybrid AI inference (Ollama, Cloud API, or Web-Based).
* **Role:** Receives commands from the Android app and routes web tasks to the desktop browser extension and native desktop tasks to its embedded Python backend.

### 3. 🌐 [Autonion-Extension (Desktop Browser Extension)](https://github.com/Autonion/Autonion-Extension/blob/master/README.md)
An AI-powered browser automation extension for Chromium-based desktop browsers.
* **Key Features:** AI-driven DOM execution, local WebSocket syncing with Autonion-Agent, and dedicated content scripts for interacting with LLM interfaces like ChatGPT and Gemini.
* **Role:** Executes semantic automation plans inside the desktop browser DOM (clicking, typing, navigating) as requested by `Autonion-Agent`.

### 4. 📱🌐 [Autonion-Android-Extension (Mobile Browser Extension)](https://github.com/Autonion/Autonion-Android-Extension/blob/master/README.md)
A companion browser extension for Android browsers that support WebExtensions (such as Lemur Browser; Automation Companion also supports Kiwi and Firefox Nightly).
* **Key Features:** Semantic DOM snapshot extraction, local WebSocket relay, and LLM-driven execution inside the mobile browser.
* **Role:** Bridges mobile web pages to **Automation Companion** so the Semantic Automation engine can act on DOM elements rather than relying solely on the accessibility tree.

---

## 🔗 How They Work Together

1. **Direct or AI-Driven Input:** Run deterministic automations (gestures, visual flows, image triggers, system context rules, or Hardware Remote) directly on Android—or use **Omni-Chat** / **Semantic Automation** for natural-language tasks.
2. **On-Device Routing & Inference:** Omni-Chat's on-device NLU classifier (heuristics + MiniLM embeddings) routes commands to instant actions, the offline FAQ/RAG store, the Android semantic agent (via on-device GGUF/MediaPipe SLM, LAN Ollama, or opt-in Cloud API), or a connected desktop.
3. **Mobile Execution:** Android tasks execute locally via Accessibility Services, native OpenCV / YOLOv11s / OCR perception, or **Autonion-Android-Extension** for mobile web pages.
4. **Desktop Execution:** Cross-device commands travel over local Wi-Fi to **Autonion-Agent**, which runs OS tasks via its Python backend or forwards browser DOM actions to **Autonion-Extension**.

## 🛠️ Tech Stack Highlights
- **Android App:** Kotlin, Jetpack Compose, Room, C++ / OpenCV (NDK), LiteRT (TFLite) / YOLOv11s, ML Kit OCR, ONNX Runtime (MiniLM), llama.cpp (GGUF), MediaPipe GenAI, LangChain4j, WebSockets.
- **Desktop Agent:** Flutter, Dart, Python, mDNS, WebSockets.
- **Browser Extensions:** JavaScript, Chrome Extension Manifest V3.

## 📄 Licensing
Autonion components are licensed under the PolyForm Noncommercial License 1.0.0, permitting personal, research, and educational use.
