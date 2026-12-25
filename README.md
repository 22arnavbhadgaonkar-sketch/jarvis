# JARVIS — Just A Rather Very Intelligent System

A local-first personal AI assistant foundation inspired by Tony Stark's JARVIS from Iron Man.

This build delivers the JARVIS command-center interface, the voice interaction system with local **“Hey JARVIS”** wake-word activation, the J.A.R.V.I.S. personality and dialogue layer, a configurable AI language model connection with persistent memory on the local core, secure computer control in the Windows desktop app and in a web browser on the same Windows PC, and Windows packaging. Type or speak a message and the local core asks the configured AI service for an answer, then shows and speaks the reply. Until an AI key is set on the core, typed and spoken messages get a clear system notice that says so. It does not pretend otherwise.

## What works now

- **Interface:** React 19, TypeScript, Vite, and a responsive JARVIS-style HUD in blue and cyan on a near-black (`#05080D`) background.
- **Arc reactor:** a reusable `ArcReactor` component takes a `state` property: `idle`, `listening`, `thinking`, `speaking`, `processing`, or `error`, and a `level` from 0 to 1 for the core glow. It has seven layers: an outer ring that turns clockwise, a second ring that turns counterclockwise, a slow inner ring, a pulsing blue core, particles that orbit the center, thin scan lines, and smooth light changes. Each state changes the speed, color, and glow. The dashboard uses `idle`, `listening` while the microphone captures speech, `thinking` while a voice turn goes to the core or a core check runs, `speaking` while J.A.R.V.I.S. speaks, and `error` when the core is offline. In `listening`, a circular sound-wave ring reacts to the listening state; the browser speech API does not report loudness, so the bars do not follow microphone volume. During `speaking`, `level` follows the live speech-activity signal (see **Voice system**). The `processing` state is available for future work that needs it.
- **Left panel:** System status, AI status, microphone status, and connection status use real data from the core and the browser. Microphone status shows **Wake word live**, **Wake word** (starting), **Armed**, **Muted**, **Listening**, **Available**, or **Unavailable**. Build, uptime, and response time sit below them.
- **Right panel:** Local date and time, a clearly marked weather placeholder, recent commands, and session notifications.
- **Command bar:** Type a message and press **Send**, or press Enter. Typed messages take the same path as voice turns: the voice console shows your message and a **Thinking** loading state, the local core asks the AI service, and the reply is shown and spoken. The message is saved to **Recent commands** on this device (`localStorage`). A new message or the microphone interrupts a slow request. Press a recent command to load it back into the input, or press **Clear** to remove the list. A separate **Mute** button next to the microphone button mutes the microphone at once, stops wake-word listening and voice input, and turns red as **Unmute** while muted.
- **Voice interaction:** Press the microphone button to start a voice turn:
  1. In the Windows desktop app, JARVIS warms the local Windows speech worker, speaks a short listening line, and then starts Windows Speech Recognition on the PC. In a web browser, the page asks for microphone permission, then Web Speech recognition starts. The reactor changes to `listening`.
  2. In a web browser, recognized speech appears live in the voice console; in the desktop app, the phrase appears when you stop speaking. When a phrase is final, the text is saved to **Recent commands** and sent to the assistant pipeline (`POST /api/assistant/turn`). The local core adds the J.A.R.V.I.S. system prompt, approved memories, and recent conversation turns, then asks the configured AI service. The reactor changes to `thinking`.
  3. The reply text is shown and spoken with browser speech synthesis. The reactor changes to `speaking`, and the waveform and core glow follow the live speech-activity signal. When speech ends, the reactor returns to `idle`.
  - Press the mic again while listening to stop. Press it while thinking, speaking, or paused to interrupt at once and start a new listening session.
- **Wake word:** Turn on **Settings → Voice → Wake word** to listen for **“Hey JARVIS”** while J.A.R.V.I.S. is powered on and idle. A local openWakeWord model detects the phrase on this device; no audio goes to the AI service while it listens. On detection the engine releases the microphone, the reactor changes to `listening`, J.A.R.V.I.S. says **“At your service, Sir.”**, and then the microphone opens for one command. The command goes through the same AI brain and spoken reply, and J.A.R.V.I.S. returns to standby. While the engine listens, the command bar (or voice console) shows **MIC LIVE** with moving bars. See **Wake word** below.
- **Voice console and playback controls:** A strip above the command input shows the current phase, your recognized speech, the J.A.R.V.I.S. reply, and the output waveform. While J.A.R.V.I.S. speaks, **Pause** (or **Resume**) and **Stop** control playback. Pause uses native speech synthesis pause when the voice supports it; when a voice ignores pause, the provider stops the utterance and resumes from the last known word boundary (or from the start when the voice reports no boundaries). When the turn is idle, **Dismiss** closes the strip. While the console is visible, it replaces the small voice status block; when no voice exchange is shown, that block reports **Voice ready** or **Voice off**. When the wake word is listening at idle, both the block and the console show **MIC LIVE** with moving bars and **Say “Hey JARVIS”**; with the microphone muted they show **Mic muted** and **Press Unmute to allow listening**.
- **Personality and dialogue:** J.A.R.V.I.S. is a calm, polite, sophisticated British male assistant with light dry humor who addresses the user as **Sir**. Preset voice lines cover startup, listening, thinking, success, error, humor, and shutdown. They play only in their own moments, never over a conversation, and never repeat back to back. AI replies take priority over every preset line. See **Personality and dialogue** below.
- **Voice settings:** In **Settings → Voice**, choose the voice (the automatic choice prefers a natural British English male voice), and set speaking speed, pitch, and volume. **Test voice** speaks a sample with the current settings. A saved voice that is no longer installed falls back to the automatic voice.
- **AI conversations:** Typed and spoken messages go to a configurable AI language model through the local core. The AI handles natural conversation, general questions, explanations, summaries, research help, writing help, and follow-up questions. Every request carries the J.A.R.V.I.S. personality prompt and the recent conversation. AI replies are shown in the voice console and spoken by the same text-to-speech system. See **AI service and memory** below.
- **Computer control (Windows desktop app and local browser):** On Windows, JARVIS can open permitted apps and websites, search the web, report the time, battery, and system information, set timers and reminders, keep a personal task list, and send media keys. JARVIS speaks the real result. This works in the desktop app, and in a web browser that talks to the local core on the same Windows PC (`npm run dev` or `npm start`). A hosted preview, a remote browser, or another operating system gets an honest notice that computer control needs the desktop app on the PC. See **Computer control** below.
- **Persistent memory:** Approved memories (user preferences, preferred assistant settings, and useful personal context) and conversation history stay on the local core in `data/memory.json`. The AI can propose a memory, but nothing is saved until you press **Save memory**. **Settings → Memory** lists saved memories, adds a memory, forgets one, and clears the conversation history. API keys never reach the browser.
- **Voice providers:** Speech input and output sit behind provider interfaces in `frontend/src/voice/`. `providers.ts` exports the active providers (`activeSpeechInput` and `activeSpeechOutput`). In the Windows desktop app, speech input is `desktopSpeechInput`, which uses Windows Speech Recognition on the PC through a fixed worker in the Electron main process. In a web browser, it is `browserSpeechInput`, which uses the browser Web Speech recognition API. Speech output uses browser speech synthesis. Each input provider can use its optional `prepare()` step before `start()` opens a session (microphone access in a browser, a warm speech worker in the desktop app); a replacement provider can supply its own step or handle access in `start()`. To use a better speech service, implement the same interfaces and change those two exports. No key or provider detail reaches the page from the core.
- **Permissions and unsupported browsers:** In a web browser, microphone permission uses `getUserMedia` before recognition starts; in the Windows desktop app, Windows Speech Recognition opens the default microphone directly. Denied access, missing devices, a busy microphone, an insecure page, a missing English speech recognizer, and unsupported speech input or output each show a clear message in Notifications and in the voice console. Speech input starts only after a direct press of the microphone button, or after a real local wake-word detection when wake word is on. Nothing simulates microphone recognition. If the wake-word engine cannot open the microphone or load, it stops, the wake-word preference turns off, and the message appears in Notifications and under the toggle in Settings.
- **Notifications:** Real events appear here: core link start, loss, or recovery, saved voice commands, AI service errors (rejected key, quota, timeout, unreachable service), network failures, memory saves, voice replies that could not start, and microphone permission problems. Use **Clear** to empty the list.
- **Honest live status:** The top pill reads **System online**, **System linking**, or **System offline** from the real core check. When the core is offline, the reactor shows a brief red warning glow and the caption changes to **Link lost**.
- **Saved settings:** Voice selection, speaking speed, pitch, volume, reduce motion, 12/24-hour clock, the wake-word preference, and microphone mute, stored in `localStorage`. Reduced motion follows the operating system by default. Microphone mute stays on across reloads until you press **Unmute**.
- **Shut down and power on:** Press **Shut down** to hear the shutdown line and switch to the offline screen. **Power on** brings the dashboard back with a new startup greeting. Pressing the microphone during the shutdown line cancels the shutdown and starts listening instead.
- **Local core:** A Node.js HTTP API with `GET /api/health` (version, uptime, runtime, assistant readiness), `POST /api/assistant/turn` (desktop actions and AI conversation turns with history), `POST /api/assistant/confirm` (approve or cancel a pending desktop action), `GET /api/desktop/status`, `GET /api/desktop/events` (timer and reminder notices for a browser page), and memory routes (`GET /api/memory`, `POST /api/memory`, `POST /api/memory/forget`, `POST /api/memory/clear`). Without a configured AI key, a chat turn returns an honest system notice with `handled: false`.
- **Desktop shell:** Electron with `contextIsolation`, a sandboxed renderer, no Node access in the page, a strict CSP, and a single-instance window. Memory and computer-control data live in the app's user-data folder. The desktop main process supplies the validated Windows host for computer control.
- **Windows packaging:** electron-builder configuration for an NSIS installer (`x64`).

## Not in this build

- Assistant actions beyond the permitted desktop list (files, email, smart home, arbitrary programs or shell commands). The AI never chooses or runs an action; see **Computer control**.
- Computer control from a hosted preview, a browser on another device, or a core on macOS or Linux. Browser computer control works only when the local core runs on the same Windows PC.
- AI web browsing, live data, or AI tool use. Web search opens Google results in the default browser; the AI itself answers from what it knows and should say when information may be out of date.
- Streaming replies. A reply arrives whole, then J.A.R.V.I.S. speaks it.
- Weather data.
- Wake phrases other than **“Hey JARVIS”**, wake-word training, or wake-word detection in browsers without WebAssembly, Web Audio, and microphone access.
- Wake listening during a command, a reply, or the startup greeting. The wake engine runs only while J.A.R.V.I.S. is idle; it is not an always-on recorder.
- Cloud speech-to-text or a Whisper model. In the Windows desktop app, Windows Speech Recognition transcribes commands on the device and needs an English speech recognizer in Windows. In a web browser, the Web Speech API recognizes the command, and some browsers send that command audio to their speech service. The wake phrase itself is always scored on this device.
- Simulated microphone recognition, a recorded-audio fallback, or server-side speech services.

## Project layout

```text
jarvis/
├─ frontend/                    React interface (Vite + TypeScript)
│  ├─ src/
│  │  ├─ components/            ArcReactor, BrandMark, CommandBar, HudPanel, Icon, LocalTimePanel,
│  │  │                         MemorySettings, NotificationsPanel, PanelAction, Readout,
│  │  │                         RecentCommandsPanel, SettingsDialog, ShutdownScreen, StatusRow,
│  │  │                         SystemStatusPill, SystemsPanel, Toggle, VoiceDeck, VoiceVisualizer,
│  │  │                         WeatherPanel
│  │  ├─ pages/                 CommandCenterPage
│  │  ├─ dialogue/              Voice line library and dialogue manager (rotation, no repeats)
│  │  ├─ voice/                 Provider interfaces and active switch, browser and Windows desktop
│  │  │                         speech input, speech output, microphone permission, local wake-word
│  │  │                         engine (wakeWord.ts),
│  │  │                         speech activity signal, error copy, voice settings and voice ranking
│  │  ├─ ai/                    Assistant readiness types and UI copy
│  │  ├─ services/              HTTP client, health schema, assistant turn client, memory client, desktop bridge
│  │  ├─ hooks/                 useClock, useSystemHealth, useSettings, useCoreLinkNotifications,
│  │  │                         useVoiceInteraction, useWakeWord, useSpeechVoices, useRecentCommands,
│  │  │                         useNotifications
│  │  ├─ settings/              Preferences store and React context
│  │  └─ assets/                Logo, local fonts with their licenses, and ONNX Runtime Web runtime files
│  └─ public/                   Favicon; wakeword/ holds the local openWakeWord models, the mic worklet,
│                              and NOTICE.txt (licenses and checksums)
├─ backend/                     Local core API (Node.js + TypeScript, no runtime dependencies)
│  └─ src/
│     ├─ ai/                    Assistant pipeline, J.A.R.V.I.S. personality prompt, LLM config,
│     │                         OpenAI-compatible Chat Completions provider, memory tag parser
│     ├─ desktop/               Permitted desktop actions: fixed catalog, command parser, automation
│     │                         store (tasks, reminders), desktop service, confirmations, and the
│     │                         browser local host
│     ├─ memory/                Persistent memory store and types (approved memories, history)
│     ├─ config/                Environment loading
│     ├─ http/                  API routes and static file server
│     └─ health.ts, server.ts, index.ts
├─ data/                        Created at runtime: memory.json, automation.json (gitignored)
├─ desktop/                     Electron main process, sandboxed preload, and the Windows desktop host
│                               (desktop-host.cjs)
├─ scripts/dev.mjs              Starts the core and the interface together
├─ build/icon.ico               Windows application icon
└─ electron-builder.yml         Windows NSIS packaging config
```

## Run locally

Requirements: Node.js 22.12 or newer and npm.

```bash
npm install
npm run dev
```

Open <http://localhost:5173>. The local core starts at <http://127.0.0.1:8787>, and Vite proxies `/api` to it.

### Use computer control in a web browser

On Windows, the local core creates its own desktop host when it listens on `127.0.0.1` (the default):

1. Run `npm run dev` and open <http://localhost:5173>. Or run `npm run build`, then `npm start`, and open <http://127.0.0.1:8787>.
2. Type or say "JARVIS, open Notepad." or "open Calculator." JARVIS opens the permitted app on this PC and speaks the real result.
3. Say "open YouTube." or "search the web for best pizza." to open a website or a Google search in your default browser. A website that is not on the usual list asks for your yes first.
4. Timers and reminders run in the core. While the page is open, it asks the core for new notices every few seconds and shows and speaks them.

Browser computer control is on only when the PC runs Windows and the core listens on `127.0.0.1` or `localhost`. Open the page at `localhost` or `127.0.0.1`. A page at a LAN address such as `192.168.x.x` cannot control the PC unless you add that origin to `FRONTEND_ORIGINS`. A hosted preview, a page on another device, or a core on macOS or Linux gets the honest notice that computer control needs the desktop app. Nothing is faked.

Other commands:

| Command | What it does |
| --- | --- |
| `npm run build` | Type-check and build the interface, then compile the backend. |
| `npm start` | Serve the built interface and API from the core. Run `npm run build` first. |
| `npm run desktop` | Build, then open the Electron desktop shell. |
| `npm run package:win` | Build a Windows NSIS installer in `release/`. Run this on Windows with its packaging tools installed. |
| `npm run typecheck` | Type-check frontend and backend. |

## Voice system

```text
mic press or typed message
  → activeSpeechInput.prepare()      microphone access in a browser; warm Windows speech worker in the desktop app
  → listening voice line             dialogue/dialogue.ts → spoken, then the mic opens
  → activeSpeechInput.start()         voice/speechInput.ts  (Web Speech in a browser; Windows Speech Recognition in the desktop app)
  → final text or typed text → beginTurn()   saved to Recent commands
  → thinking voice line              while sendAssistantTurn() runs
  → sendAssistantTurn()               services/assistant.ts → POST /api/assistant/turn
  → runAssistantTurn()               backend/src/ai/assistant.ts
      system prompt + approved memories + recent turns   ai/personality.ts, memory/store.ts
      → llmProvider.ts               POST LLM_BASE_URL/chat/completions (key in header)
      → remove [[memory:...]] tags   ai/memoryTags.ts → proposals for user approval
      → save user message + reply    memory/store.ts → memory.json
  → reply text → activeSpeechOutput   voice/speechOutput.ts (browser speech synthesis,
                                      using the saved voice, speed, pitch, and volume)
  → pause / resume / stop / interrupt → useVoiceInteraction.ts
  → reactor level and waveform        voice/speechActivity.ts
```

A wake-word detection enters this loop at `activateFromWake()`: it speaks the fixed line **“At your service, Sir.”** instead of the random listening line, then opens the recognizer for one command. Everything after that point is the same pipeline shown above. See **Wake word** below.

`POST /api/assistant/turn` accepts JSON with a `text` string (1 to 2000 characters). With no AI key configured it returns an honest system notice:

```json
{
  "handled": false,
  "reply": { "text": "I heard you, Sir, but the AI brain is not connected yet. I cannot process that command." },
  "assistant": { "linked": false, "provider": null, "detail": "No AI model is configured. Set LLM_API_KEY and LLM_MODEL on the local core." },
  "memoryProposals": []
}
```

With a configured AI service, the route returns the cleaned assistant reply and any memory proposals:

```json
{
  "handled": true,
  "reply": { "text": "Certainly, Sir. The interested party is Albert Einstein." },
  "assistant": { "linked": true, "provider": "Baseten", "detail": "Model zai-org/GLM-5.3 is connected on the local core." },
  "memoryProposals": [{ "category": "preference", "content": "Prefers short answers" }]
}
```

Memory proposals are never saved automatically. A failed AI call returns a non-2xx status with `{ "error": "..." }`; the interface shows and speaks that error as a **System notice**, never as an answer. See **AI service and memory** below for the error rules and the memory routes.

### Waveform and reactor glow

Browser speech synthesis plays audio but does not give the page its audio samples. So the browser provider never reports a measured level. The waveform and reactor level then follow `sampleSpeechActivity()`: a speech-activity envelope that moves only while audio plays, follows the real start, word boundary, pause, resume, and end events, and returns to zero when idle. It is **not** a measurement of speaker output amplitude, and the interface does not claim that it is.

A replacement speech output provider that can read its audio output calls `handlers.onLevel(level)` with a measured level from 0 to 1. The hook stores that level in the shared `SpeechActivity`, and the waveform and reactor then follow the measured output. A future server or cloud voice can report real levels this way.

### Replace a provider

- **Speech to text:** `frontend/src/voice/speechInput.ts` holds two built-in providers: `desktopSpeechInput` (Windows Speech Recognition in the desktop app) and `browserSpeechInput` (Web Speech in a browser). `providers.ts` selects the desktop provider when `usesDesktopSpeechInput()` is true. To use another service, implement `SpeechInputProvider` from that file and assign it to `activeSpeechInput` in `providers.ts`. `prepare()` is an optional access step before `start()` opens a session.
- **Text to speech:** implement `SpeechOutputProvider` from `frontend/src/voice/speechOutput.ts` and assign it to `activeSpeechOutput` in `frontend/src/voice/providers.ts`. The hook passes the saved voice settings as the third argument of `speak(text, handlers, settings)`. A provider that cannot use browser voice URIs can map the settings to its own voice choices. Keep speech keys on the core or a trusted service, never in frontend code.

## Wake word

JARVIS can listen on this device for one phrase: **“Hey JARVIS”**.

### Use it

1. Open **Settings → Voice** and turn on **Wake word**. The browser may ask for microphone access. The status line under the toggle shows the live state: **Starting the local wake-word engine…**, then **Microphone is live. Listening locally for “Hey JARVIS”…**.
2. When the engine is ready, the status block in the command bar (or the voice console, if it is visible) shows **MIC LIVE · Say “Hey JARVIS”** with moving bars. **Systems → Microphone status** reads **Wake word live · Microphone is active. Listening locally for “Hey JARVIS”**.
3. Say **“Hey JARVIS”**. The local model must score the phrase at or above 0.5. On detection the engine stops and releases the microphone at once, the reactor changes to `listening`, and the settings dialog closes if it was open.
4. J.A.R.V.I.S. says **“At your service, Sir.”**. When the line ends (or after 2.5 seconds at most), the microphone opens for one command and the voice console shows **Listening**.
5. Say your command. It goes through the same AI brain as a manual voice turn. The reply is shown and spoken, and when speech ends J.A.R.V.I.S. returns to standby (`idle`) and the wake engine starts again.

- After a page reload with wake word saved on, browsers wait for a user gesture before they start audio capture. The status block shows **Wake word · Click or press a key to start**. Press that block, or click or press any key except **Mute** and the mic button.
- The engine runs only while wake word is on, the microphone is not muted, J.A.R.V.I.S. is powered on, and the voice phase is `idle`. It stops while a command is captured, while the AI works, while a reply plays, while the microphone is muted, and after shutdown. It starts again when J.A.R.V.I.S. is idle and the microphone is free.
- Turn the **Wake word** toggle off at any time to stop listening immediately. **Mute** stops it immediately too.

### Local detection and privacy

- The wake phrase is scored in the browser by an openWakeWord model (`hey_jarvis_v0.1.onnx`) through openWakeWord's browser port (`openwakeword-web`) and ONNX Runtime Web (WebAssembly). The models and microphone worklet are served from `frontend/public/wakeword/` (about 3.6 MB of models), and the ONNX Runtime Web glue module and WebAssembly binary (about 15 MB) are bundled assets from `frontend/src/assets/wakeword/`. All of these files come from the local core.
- Microphone audio frames go only to the local model while it listens. The wake engine makes no network request, calls no AI API, and stores no audio. The AI service receives only the recognized command text, exactly as in a manual voice turn.
- The wake engine needs a secure page (HTTPS, localhost, or the desktop shell), `getUserMedia`, WebAssembly, and Web Audio with AudioWorklet. If one is missing, the wake toggle is disabled and the reason is shown.
- **After** detection, the active speech input provider takes one command. In the Windows desktop app, Windows Speech Recognition processes the command on the device. In a web browser, the browser Speech Recognition provider takes it, and some browsers (such as Chrome) send that command audio to their speech service. The wake phrase itself is always local, and typed messages never use the microphone.

### Microphone mute and active indicator

- The **Mute** button sits next to the microphone button in the command bar. Muting releases the wake listener at once, cancels a wake acknowledgement or command listening, and turns the button red as **Unmute**. The manual mic button then only shows a reminder that the microphone is muted. Mute is saved across reloads; press **Unmute** to allow listening again.
- The reactor shows `listening` from the moment of detection, through the wake line and the open command microphone, until the command is final or cancelled. During the wake line (and the manual listening line) the microphone is not open yet: the voice console shows **Listening** with **Speak when the line ends**, **Systems → Microphone status** reads **Preparing**, and the mic button does not pulse. Once the recognizer captures audio, the mic button pulses and **Systems → Microphone status** reads **Listening**.
- **MIC LIVE** with moving bars in the command bar or voice console means the local wake engine is scoring microphone audio at idle. **Systems → Microphone status** reads **Wake word live** only in that state. While muted, the interface reads **Mic muted** or **Muted**.

### Errors

- If the browser blocks the microphone (permission denied, no device, busy microphone, insecure page), the microphone start times out, the engine or model fails, or audio frames stop for 4 seconds while listening, the engine stops and releases the microphone. The wake-word preference turns off, and a plain message appears in Notifications and under the toggle in **Settings → Voice**. There is no fake or recorded fallback.
- If speech recognition fails after detection (for example the microphone is taken by another app), the voice pipeline returns to standby and shows the normal voice error notice.

### Engine files and license

- `frontend/public/wakeword/` holds the models (`models/`), `mic-worklet.js`, and `NOTICE.txt` with sources and SHA-256 checksums. The ONNX Runtime Web glue module (`ort-wasm-simd-threaded.mjs`) and WASM binary (`ort-wasm-simd-threaded.wasm`) are bundled assets from `frontend/src/assets/wakeword/`.
- openWakeWord and `openwakeword-web` are Apache-2.0. ONNX Runtime Web is MIT. The pre-trained openWakeWord classifiers, including `hey_jarvis_v0.1.onnx`, are **CC BY-NC-SA 4.0** (non-commercial, attribution, share-alike). Review that license before any commercial use, or replace the model with one you may use. The shared feature models come from the same openWakeWord release.
- Tuning constants (score threshold 0.5, 80 ms frames, 30 s microphone start timeout, 4 s stall timeout, paths) are in `frontend/src/voice/wakeWord.ts`. The worklet resamples the browser audio rate to the 16 kHz rate that the model needs.

## Personality and dialogue

J.A.R.V.I.S. is a sophisticated British male assistant: calm, intelligent, professional, polite, naturally spoken, with slight sarcasm and dry humor. He addresses the user as **Sir**. The preset lines live in `frontend/src/dialogue/voiceLines.ts`:

| Moment | Lines |
| --- | --- |
| Startup | "Good evening, Sir. All systems are operational." · "JARVIS online. How may I assist you?" · "Welcome back, Sir." |
| Listening | "I'm listening, Sir." · "Yes, Sir?" · "At your service." |
| Wake word | "At your service, Sir." (fixed line) |
| Thinking | "One moment, Sir." · "Allow me to investigate." · "Processing your request." |
| Success | "Certainly, Sir." · "Consider it done." · "Right away." |
| Error | "I'm afraid something went wrong, Sir." · "That operation was unsuccessful." |
| Humor | "An interesting decision, Sir." · "I shall try not to judge." · "Your confidence is admirable, Sir." |
| Shutdown | "Shutting down. Until next time, Sir." |

How the dialogue behaves:

- **Startup:** after the core is first confirmed online, J.A.R.V.I.S. greets once with a startup line. The evening line is used only in the evening (17:00–04:59), "Welcome back, Sir." only after an earlier greeting, and the previous greeting is never repeated on the next start. A greeting never interrupts a conversation that has already started. Browsers can block audio before the first click or key press. Then the startup line stays on screen without sound and plays on the first gesture while J.A.R.V.I.S. is idle. If that first gesture is the microphone button, the voice turn starts instead.
- **Listening:** after microphone access is granted, J.A.R.V.I.S. speaks a listening line first and opens the microphone when the line ends (or after a short limit). This keeps the open microphone from recording his own voice. Press the mic during the line to cancel.
- **Thinking:** while the pipeline works, a thinking line plays. If an AI reply arrives, it takes priority and replaces the thinking line at once. A system notice (such as the honest "AI brain is not connected" reply) waits for the thinking line to finish, so J.A.R.V.I.S. never cuts himself off. Pipeline failures speak an error line plus the specific reason and stay marked **System notice**.
- **Success and error:** only a manual system check (the refresh icon in **Systems**) speaks a result line. Auto checks every 20 seconds stay quiet. Result lines play only when no voice turn is active, and a slow check that finishes after shutdown stays silent on the offline screen. Until an action layer exists, a manual system check and an unusual voice setting are the only honest preset success and humor moments; AI replies never get preset lines added.
- **Humor:** one dry remark may follow a very slow, very fast, very low, or very high speed or pitch setting in **Settings → Voice**, after the slider settles. It plays at most once per Settings visit, only when J.A.R.V.I.S. is idle, and is captioned under the voice controls.
- **Shutdown:** **Shut down** interrupts any voice work, speaks the shutdown line, then shows the offline screen. **Power on** plays the next startup greeting. The microphone cancels a shutdown that is still speaking its line. Pausing the shutdown line holds the shutdown until you resume or press **Stop**.
- **No random talk:** preset lines never play on a timer or over an active turn. One line is selected per moment, and the last line of each category is saved in `localStorage` (`jarvis.dialogue.v1`) so the same line is not used twice in a row, including across reloads.
- **AI priority:** when an AI provider is linked and returns `handled: true`, the reply is shown and spoken as-is. The thinking line stops at once, and no preset line is added before or after the AI answer.
- **Personality for AI replies:** `backend/src/ai/personality.ts` holds `JARVIS_PERSONALITY`, `JARVIS_SYSTEM_PROMPT`, the memory protocol, and `buildAssistantSystemPrompt()`. `runAssistantTurn()` sends that system prompt, the approved memories, recent conversation turns, and your message to the AI service. The prompt asks for natural British English, the address "Sir", light dry humor, plain speech-friendly text, honest limits, and no claims of actions that no tool confirmed.

Voice settings are stored in `jarvis.preferences.v1` under `voice`: `voiceURI` (or `null` for the automatic British English male ranking), `rate` (0.5–1.5), `pitch` (0.5–1.5), and `volume` (0–1). Every value is validated and clamped on load. The same record holds `wakeWordEnabled` (default `false`) and `micMuted` (default `false`). The browser speech provider applies them to each utterance, including the startup, listening, thinking, result, humor, and shutdown lines, so every spoken line uses the chosen voice. **Test voice** replaces current speech output, but it does not cut off listening or a pending request; it says when J.A.R.V.I.S. is busy.

## AI service and memory

JARVIS uses any AI service that speaks the OpenAI-compatible Chat Completions API. The local core holds the key and makes every request; the browser only talks to the core.

### Connect an AI model

1. Get an API key and a model name from your AI provider. Baseten Model APIs, OpenAI, OpenRouter, Groq, and a local Ollama server all work with the settings below.
2. Add the settings to `backend/.env` (or `.env` in the project root):

   ```dotenv
   # Example: Baseten Model APIs
   LLM_API_KEY=<your key>
   LLM_BASE_URL=https://inference.baseten.co/v1
   LLM_MODEL=zai-org/GLM-5.3
   LLM_PROVIDER_LABEL=Baseten

   # Example: OpenAI
   # LLM_API_KEY=<your key>
   # LLM_BASE_URL=https://api.openai.com/v1
   # LLM_MODEL=gpt-4o-mini

   # Example: local Ollama
   # LLM_API_KEY=ollama
   # LLM_BASE_URL=http://127.0.0.1:11434/v1
   # LLM_MODEL=llama3.1
   ```

3. Restart the core (`npm run dev` or `npm start`). **Systems → AI status** changes from **Not linked** to the provider name with `Model <name> is connected on the local core.` If setup is incomplete, it says what is missing.

The core sends `POST LLM_BASE_URL/chat/completions` with `Authorization: Bearer <LLM_API_KEY>` and this body:

```json
{
  "model": "zai-org/GLM-5.3",
  "messages": [
    { "role": "system", "content": "J.A.R.V.I.S. personality, memory rules, and approved memories" },
    { "role": "user", "content": "Earlier message" },
    { "role": "assistant", "content": "Earlier reply" },
    { "role": "user", "content": "Your new message" }
  ],
  "stream": false
}
```

`LLM_MAX_TOKENS` and `LLM_TEMPERATURE` are added only when set. Up to 16 recent messages (8000 characters) are sent as context, oldest first, so follow-up questions work. If the provider needs a plain JSON reply, it returns `choices[0].message.content`; string content and content-part arrays are both read.

### Error handling and network interruptions

Nothing is faked. A failed request never becomes an answer and is not saved to conversation history.

| Situation | What happens |
| --- | --- |
| No key or model set | `handled: false` notice: the AI brain is not connected yet. |
| Core offline or network down | Honest system notice: cannot reach the local core, so the command cannot be answered. |
| AI service rejects the key (401/403) | Error line plus "The AI service rejected the API key. Check the server configuration." |
| Model or endpoint not found (404) | Error line plus "The AI service could not find the configured model or endpoint. Check the server configuration." |
| Quota or rate limit (429) | Error line plus "The AI service is busy or over its quota. Try again shortly." |
| AI service error (5xx) | Error line plus "The AI service is unavailable right now. Try again shortly." |
| AI request timeout | After `LLM_TIMEOUT_MS` (default 45 s), error line plus "The AI service did not answer in time. Try again." |
| Unreadable or empty AI reply | Error line plus a clear message that the reply could not be read. |
| Memory folder not writable | The reply is still shown and spoken, and a warning notification says the exchange could not be saved to conversation memory. |

While a request runs, the voice console shows **Thinking** with animated dots, the hint **Working on your request**, the reactor in `thinking`, and `aria-busy` for screen readers. A new typed message, the microphone, or **Shut down** cancels a running request. The browser closes the request and the core stops the upstream AI call (`AbortSignal`). While a reply is speaking, **Stop** ends playback. Typed and voice turns share this path, so loading and error behavior are identical.

### Memory

Memory is stored in `memory.json` in `JARVIS_DATA_DIR` (default `./data`). It holds two things:

- **Approved memories** with a category: `preference` (user preferences), `setting` (preferred assistant settings), or `context` (useful personal context). Each item has an id, text, source (`user` or `assistant`), and creation time. Limits: 50 items, 300 characters each. Duplicate text keeps one item; saving the same text with a different type updates that item's type.
- **Conversation history:** the latest 30 exchanges (60 messages), newest kept. It is saved after a successful AI reply, so follow-up questions keep context across restarts. Failed, cancelled, and empty turns are not saved and can be cleared in Settings. If the exchange cannot be written, the reply is still shown and spoken, and a warning notification says that follow-up context was not saved.

**User approval:** the AI may propose a memory by adding `[[memory:category|text]]` at the end of its reply. The core removes the tag before the reply is shown or spoken and returns the proposal in `memoryProposals`. The voice console then shows a **Remember this, Sir?** panel with **Save memory** and **Not now**. Nothing is stored until **Save memory** is pressed. A proposal never contains the API key, and the system prompt forbids proposing passwords, keys, financial details, or other secrets. If the save fails, the panel stays and an honest error appears.

**Managing memory:** **Settings → Memory** loads from the core (showing **Loading memory…** while it waits), lists saved memories with **Forget** buttons, adds a memory with a type and text, and clears conversation history. It shows how many exchanges are stored. Errors appear in the section, and buttons show their busy state.

Memory API routes:

| Route | Body | Result |
| --- | --- | --- |
| `GET /api/memory` | none | `{ memories, history: { messageCount, exchangeCount, updatedAt } }`; memories newest first. |
| `POST /api/memory` | `{ category, content, source? }` | `201 { memory }`. `source` is `user` (default) or `assistant`. Invalid input: `400`; full memory: `409`. |
| `POST /api/memory/forget` | `{ id }` | `{ removed: true }`, or `404 { error }`. |
| `POST /api/memory/clear` | `{ scope: "memories" \| "history" \| "all" }` | `{ snapshot }`. |

The core writes `memory.json` through a temporary file and rename, so a failed write cannot corrupt saved data. An unreadable file is moved aside, not overwritten. Memory files never contain API keys.

## Environment variables and API keys

Copy `.env.example` to `backend/.env` (or `.env` in the project root) and edit values there. The core loads `backend/.env` first, then the root `.env`. Existing process environment variables always win.

| Variable | Default | Purpose |
| --- | --- | --- |
| `HOST` | `127.0.0.1` | Core bind address. Loopback keeps the API local. |
| `PORT` | `8787` | Core port. In the desktop shell the core uses a free loopback port. |
| `FRONTEND_ORIGINS` | local dev origins | Comma-separated origins allowed to call the API directly with CORS. While local browser computer control is on, pages on `localhost` / `127.0.0.1` / `[::1]` or the core's own origin may call the API; add other origins (for example a LAN address) here. |
| `JARVIS_STATIC_DIR` | `frontend/dist` | Optional override for built interface files. |
| `JARVIS_DATA_DIR` | `./data` | Folder for `memory.json` and `automation.json`. The desktop shell uses its user-data folder. |
| `LLM_API_KEY` | empty | API key for the AI service. Required for AI replies. |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible API base URL. Remote hosts must use HTTPS; plain HTTP works only for localhost. |
| `LLM_MODEL` | empty | Model name or slug for the AI service. Required for AI replies. |
| `LLM_PROVIDER_LABEL` | derived from URL | Display name for AI status, such as `Baseten`. |
| `LLM_TIMEOUT_MS` | `45000` | AI request timeout, clamped to 5000–50000 ms. |
| `LLM_MAX_TOKENS` | empty | Optional `max_tokens` value sent with each request. |
| `LLM_TEMPERATURE` | empty | Optional `temperature` value from 0 to 2 sent with each request. |
| `BASETEN_API_KEY`, `BASETEN_MODEL_ID`, `BASETEN_API_URL` | empty | Optional fallbacks for the three `LLM_*` core values. |
| `VITE_API_BASE_URL` | empty (same origin) | Optional frontend API base URL. Never use `VITE_*` for secrets. |

**API key rule:** all API keys are backend-only. Put `LLM_API_KEY` in `backend/.env`, in `.env` in the project root, or in the core process environment. The core reads the key directly and sends it only in the `Authorization` header to `LLM_BASE_URL/chat/completions`. The key is never sent to the browser, never written to `memory.json`, and is removed from server log snippets. Never put a key in `frontend/.env`, in a `VITE_*` variable, or in source code. `.env.example` marks every variable and gives provider examples.

## Desktop build

`npm run desktop` builds the interface and core, then starts Electron. The main process starts the local core on `127.0.0.1` with a free port, loads the built interface from that same origin, and closes the core when the app quits. The core serves the wake-word files from the same origin, and the page security policy allows WebAssembly (`'wasm-unsafe-eval'`, which does not allow JavaScript `eval`), so wake-word detection also runs locally in the desktop shell. Persistent memory is stored under the app's user-data folder (`memory/memory.json`). AI settings come from environment variables (or `backend/.env`), the same as the core. The main process also passes the desktop host (`desktop/desktop-host.cjs`) to the core, so computer-control commands run in the real Windows environment, and computer-control data is stored in `automation.json` in the same user-data folder.

Voice input in the desktop shell uses Windows Speech Recognition on the PC. The main process starts a fixed PowerShell speech worker (`System.Speech`, English recognizer) before the listening line, stops it after the command, and also stops an unused worker after 20 seconds. The worker loads a fixed command grammar for the permitted commands and names (open app and website phrases, time, battery, system info, media keys, task list, and timer amounts) so Windows recognizes those phrases more reliably than free dictation. It also loads dictation, with fixed lead-in phrases for reminders, task text, and web searches. If a grammar rule fails to load, dictation alone still runs. The sandboxed page calls only `prepareSpeech`, `recognizeSpeech`, and `cancelSpeech` through the preload bridge; those calls take no arguments and send no audio, and the page only receives recognized text. The worker reads only the fixed words `listen` and `quit` on standard input. No audio goes to Google or to the AI service; only the recognized command text goes to the local core. If Windows has no English speech recognizer, JARVIS says so in a notice and typed commands still work. In a web browser that uses the local core on the same Windows PC, computer control works too; other browser setups get an honest notice. See **Computer control**.

For a Windows installer, run `npm run package:win` on Windows. The installer is written to `release/`. To check the packaged app, start `JARVIS.exe`, confirm the screen shows **System online** and **Shell: Windows desktop** in Settings, then close the window and confirm the app exits.

## Computer control

On Windows, JARVIS can act on the PC through a small, fixed set of permitted actions. It works in the JARVIS desktop app and in a web browser that uses the local core on the same Windows PC. It answers with the real result: what opened, what the battery reads, what was saved. The AI model never chooses an action, never writes a command, and never runs anything. A deterministic parser on the local core reads the command. The Electron main process, or the local core host in browser mode, runs only the validated action.

| What you can say | What happens |
| --- | --- |
| "JARVIS, open Google." · "Open Notepad." · "Launch the calculator." | Opens a listed website or app. JARVIS replies "Certainly, Sir. Opening Google." |
| "Open example.com" | Asks first: the website is not on the usual list. See **Confirmations** below. |
| "Search the web for best pizza." · "Google open source licenses." | Opens Google search results in the default browser. |
| "What time is it?" | "It is currently 10:42 AM, Sir." (real local time). |
| "Check my battery." · "Is my laptop charging?" | Real battery level and charging state from Windows. |
| "System info." · "How much RAM do I have?" | OS build, processor, logical cores, total and free memory, uptime. |
| "Set a timer for 10 minutes." · "Set a 1 hour 30 minute timer." | "A ten-minute timer has been set, Sir." The timer runs in the core. When it ends, a notification appears and is spoken when JARVIS is idle. |
| "Remind me to call Mom at 5 PM." · "Remind me in 10 minutes to take out the bins." · "Remind me tomorrow at 8 AM to call the bank." | Saves a reminder in `automation.json`. It fires with a notification and a voice line when JARVIS is idle, also after a restart. |
| "Add buy milk to my task list." · "Show my tasks." · "Complete task 2." · "Remove task 2." | Adds, lists, completes, or removes tasks. Tasks are saved in `automation.json`. |
| "Clear my task list." | Asks first. See **Confirmations** below. |
| "Play music." · "Pause the music." · "Next track." · "Previous track." · "Stop the music." | Sends the Windows media key (play/pause, next, previous, stop) to the active media player. |

Permitted apps: Notepad, Calculator, Paint, File Explorer, Settings, Task Manager, Control Panel, Snipping Tool, Google Chrome, Microsoft Edge, Mozilla Firefox, Microsoft Word, Microsoft Excel, Microsoft PowerPoint, Microsoft Outlook, Spotify, VLC media player, and Visual Studio Code. Each is started from its usual install path with a fixed executable name; if it is not installed, JARVIS says so.

Permitted websites without confirmation: Google, YouTube, Gmail, GitHub, Wikipedia, Google Maps, Netflix, Reddit, X, LinkedIn, Amazon, and Spotify Web. Other websites use strict URL rules: http or https only, a public domain name, no credentials, no IP address, no localhost, and no program files.

Other commands, including unrecognized phrases, go to the AI as normal conversation.

### Security

- **No AI-generated commands.** The AI provider receives no tools and cannot trigger an action. Text that matches a desktop command is handled by the deterministic parser on the core before the AI is called. Neither host has a shell or a command built from user text. The Electron host has no `cmd.exe`; it starts apps with fixed executable names and fixed candidate paths through `spawn` with `shell: false`, opens only validated URLs with `shell.openExternal`, and runs fixed PowerShell scripts for battery readings, the four media keys, and local speech recognition (Windows `System.Speech`, a fixed command grammar built from this repository's lists, fixed `listen`/`quit` input lines, and base64 recognized text out). The browser host (`backend/src/desktop/localHost.ts`) reuses the fixed catalog and scripts from `desktop/desktop-host.cjs`; it opens validated http(s) links with `rundll32.exe url.dll,FileProtocolHandler`, the fixed Settings page with `explorer.exe ms-settings:`, and starts apps from the same fixed list.
- **Predefined list only.** Apps and programs come from a fixed catalog. Unknown names such as "command prompt" or "powershell", and executable files, are refused with an honest reply.
- **Validated arguments.** Timers run from 1 second to 24 hours. Reminders take a duration up to 24 hours or a clock time up to tomorrow. Reminder and task text is limited to 200 characters, task lists to 100 items, reminders to 200, and searches to 200 characters. All checks and limits are in `backend/src/desktop/parse.ts` and `backend/src/desktop/catalog.ts`.
- **Confirmations.** Two actions need an explicit yes: opening a website that is not on the usual list, and clearing the whole task list. JARVIS shows a **Confirm this action, Sir?** panel in the voice console with **Confirm** and **Cancel** buttons, and also accepts a typed or spoken "yes" or "no". Each confirmation belongs to one pending action, works once, expires after 120 seconds, and is dropped when you start a different request or dismiss the console. The core creates the pending action itself; the interface can only approve or cancel it by id, not change its target.
- **No passwords or private files.** The desktop layer reads no documents, browser data, credentials, or files. It has no file-access action. The AI prompt also forbids asking for secrets.
- **Browser computer control stays on the local PC.** The core creates the browser host only on Windows, only when it listens on a loopback address, and only when the Electron app did not supply its own host. While it is active, every API request must have a loopback `Host` header (this blocks DNS rebinding). A browser `Origin` header must be a page on `localhost`, `127.0.0.1`, or `[::1]` on this PC, the core's own origin, or an entry in `FRONTEND_ORIGINS`. A hosted preview, a page from another site, or a page on a LAN address (unless it is in `FRONTEND_ORIGINS`) gets `403`; a core without a host gets the honest reply: "Computer control is not available in a web browser, Sir. Open the JARVIS desktop app to use it." Nothing is faked.

### Limits

- Computer control needs Windows. It works in the JARVIS desktop app, and in a web browser that uses a local core (`npm run dev` or `npm start`) on the same Windows PC. A hosted preview, a remote browser, or another operating system gets the honest notice.
- Launching apps from their usual install paths, battery readings, and media keys work on Windows only. On another desktop OS those actions return an honest error.
- Media keys control whichever player has focus; the core does not read or change the track name.
- Timers run while the core runs. Reminders and tasks survive a restart; a reminder that came due while JARVIS was off fires at the next start as a missed reminder.
- System information is read locally with Node.js `os`; it is not sent to the AI.

### Desktop API and files

| Route | Body | Result |
| --- | --- | --- |
| `GET /api/desktop/status` | none | `{ available, platform }`; `available` is `true` in the desktop app and in a browser with local control on Windows. |
| `GET /api/desktop/events?since=<id>` | none | `{ epoch, events, cursor }`; timer and reminder notices newer than `since`, oldest first, up to the last 50 notices. `epoch` is one value per core run, so a page resets its cursor after a restart. An invalid `since` returns `400`. Used by a browser page when no Electron bridge is present. |
| `POST /api/assistant/turn` | `{ text }` | Desktop command replies have `handled: true`, plus `confirmation: { id, prompt }` when an action waits for approval (omitted otherwise). Such turns are not saved to AI conversation history. |
| `POST /api/assistant/confirm` | `{ id, accept }` | Same reply shape as a turn: `{ handled, reply, assistant, memoryProposals }`, plus `confirmation` when another confirmation is pending. Unknown, used, or expired ids return `404`; invalid bodies return `400`. |

`automation.json` holds `{ tasks, reminders }` in `JARVIS_DATA_DIR` (in the desktop app, the user-data folder). It is written through a temporary file and rename. Timers exist only in core memory.

The desktop host is `desktop/desktop-host.cjs`, created in `desktop/main.cjs` and passed to the core through the `desktopHost` option of `startServer()`. When that option is omitted on Windows with a loopback bind address, `startServer()` creates the browser host from `backend/src/desktop/localHost.ts`. In the desktop app, timer and reminder notices go to the renderer over the `jarvis:automation` IPC channel (`window.jarvisDesktop.onAutomationEvent`), which adds a notification and speaks it when JARVIS is idle, and to a Windows system notification through Electron `Notification`. In a browser, the page polls `GET /api/desktop/events` every four seconds and shows and speaks each new notice in the same way. Pass `desktopHost: null` to `startServer()` to turn computer control off.

## How to expand

1. **AI provider:** the built-in provider speaks the OpenAI-compatible Chat Completions API, so most hosted models work with `LLM_BASE_URL`, `LLM_MODEL`, and `LLM_API_KEY` alone. For a different API shape, add an `AssistantProvider` implementation next to `backend/src/ai/llmProvider.ts` and return it from `getAssistantProvider()`. Return plain text and throw `AssistantTurnError` with a safe message on failure. Memory tags are parsed in `runAssistantTurn()`, so every provider gets approval-based memory and history.
2. **Voice:** the voice loop is complete with browser speech providers and the Windows desktop speech provider. To improve quality, replace `activeSpeechInput` or `activeSpeechOutput` in `frontend/src/voice/providers.ts`. Keep the microphone start on an explicit user action. Call `onLevel` only with real measured levels so the waveform shows measured output only when real levels exist.
3. **Weather:** add a weather route on the core that keeps any provider key on the server, then replace the weather placeholder with real values from that route.
4. **New screens:** add a page under `frontend/src/pages` and reuse components from `frontend/src/components`.
5. **New core routes:** add handlers under `backend/src/http` and keep secrets in `backend/src/config`.
6. **Desktop speech names:** when you add an app or website to `backend/src/desktop/catalog.ts`, add its common spoken spellings (for example `you tube` or `g mail`) to its aliases, and add the spoken name to `SPEECH_COMMAND_GRAMMAR` in `desktop/desktop-host.cjs`. Then Windows recognizes the new name reliably in speech commands. For a new app, also add its fixed launch entry to `APP_LAUNCH` in `desktop/desktop-host.cjs`; the desktop app and the browser host both use that list.

Fonts (Rajdhani, IBM Plex Mono, Inter) are bundled locally under the SIL Open Font License. License texts are in `frontend/src/assets/fonts/`.
