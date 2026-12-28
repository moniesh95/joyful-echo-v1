# Joyful Echo v1.0 — Offline AI Chatbot

A privacy-first, **100% offline cross-platform Flutter chatbot** that always replies — no internet, no cloud latency, and no API keys required.

🔗 **Live Web Demo:** [joyful-echo-v1.vercel.app](https://joyful-echo-v1.vercel.app)

---

## Features
- **Always Replies (14 Intent Handlers):** Greetings, check-ins, identity, capabilities, gratitude, farewell, positive & negative emotion empathy, jokes, offline weather acknowledgment, live device clock & date, privacy/offline Q&A, yes/no continuity, and reflective fallback prompts.
- **Natural Chat Pacing:** Simulated typing delay (500–1200 ms) with an animated typing indicator and automatic input locking while composing.
- **Clean Material 3 UI:** Adaptive light & dark themes (`ThemeMode.system`), custom Indigo color seed, `GoogleFonts.inter` typography, `flutter_animate` bubble transitions, auto-scrolling viewport, and clear-chat confirmation dialog.
- **100% On-Device Privacy:** Conversations stay on your device — zero network calls or external data sharing.

## Architecture
```text
lib/
├── main.dart                     # Material 3 light/dark themes & Provider bootstrap
├── models/chat_message.dart      # Immutable message model with UUID v4 IDs & timestamps
├── services/chat_service.dart    # ChangeNotifier state + 14-intent offline reply engine
├── screens/chat_screen.dart      # Responsive chat viewport, app bar & clear dialog
└── widgets/                      # Modular chat_input, message_bubble & typing_indicator
```

## Run Locally
```bash
git clone https://github.com/moniesh95/joyful-echo-v1.git
cd joyful-echo-v1
flutter pub get
flutter run
```

> **Note (Java 25 users):** If Gradle reports a Java version mismatch, point Flutter to JDK 17 or 21:
> ```bash
> flutter config --jdk-dir="C:\Path\To\jdk-17"
> flutter clean && flutter run
> ```

## Current Scope & Limitations
- v1.0 uses a deterministic **rule-based intent engine** (not a neural LLM) so it works instantaneously offline on any Android phone or browser with zero API cost.
- Messages live in session memory (no persistent local database yet — planned for v2 alongside richer intent matching).

---
Built by **Seelam Moniesh Srinivas** · [Portfolio](https://moniesh95.github.io/portfolio/) · [GitHub](https://github.com/moniesh95)