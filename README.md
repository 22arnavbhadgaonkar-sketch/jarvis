# JARVIS - Windows Desktop App

JARVIS is a local-first personal AI assistant for Windows. It has a JARVIS-style HUD, voice input and spoken replies, a local "Hey JARVIS" wake word, AI chat through an OpenAI-compatible model, persistent memory, and secure computer control.

## Get the source

The complete source is the file `JARVIS-source-v0.1.1.zip` (7.3 MB, 136 files). It includes the interface, local core, Electron host, wake-word models, fonts, and icon. It has no API keys and no build output.

SHA-256: `26f6434403c739041b8db61aa2579277e9936b5a81d34bf029f3e0286a43159a`

This repository holds the guide and the release notes. The ZIP is provided separately from the Freebuff chat where the project was built, because its large binary files (the 14.8 MB WebAssembly runtime and the 3.5 MB wake-word models) could not be uploaded through the GitHub file tools available there.

## What is new in v0.1.1

- Fixed the desktop voice input error "The browser speech service is not reachable."
- In the Windows desktop app, the microphone button and "Hey JARVIS" commands now use Windows Speech Recognition on the PC (English recognizer, no audio sent to Google). Voice input in a web browser still uses the browser Web Speech API.
- The desktop app shows a clear notice if Windows has no English speech recognizer or no microphone.
- No new packages: `npm install` is not needed again after updating.

## Update from v0.1.0

1. Download `JARVIS-source-v0.1.1.zip` (from the Freebuff chat file panel).
2. Right-click the ZIP, choose **Extract All**, and pick the same folder where `package.json` is (the old JARVIS folder). Allow Windows to replace the files.
3. Close JARVIS, then open a Command Prompt in that folder and run `npm run desktop` again.

## Run on Windows (new install)

1. Download `JARVIS-source-v0.1.1.zip` (from the Freebuff chat file panel).
2. Right-click the ZIP, choose **Extract All**, and extract it to a folder such as `C:\Users\<your name>\jarvis`.
3. Install Node.js 22.12 or newer from https://nodejs.org. After the install, open a new terminal (PowerShell or Command Prompt).
4. In the project folder, run `npm install` once.
5. (Optional) Copy `.env.example` to `backend\.env` and set `LLM_API_KEY` and `LLM_MODEL` for AI chat. Computer control works without an AI key.
6. Run `npm run desktop` to build and open the JARVIS window.
7. To make an installer, run `npm run package:win` on Windows. The installer is written to `release\JARVIS-Setup-0.1.1.exe`.

## What you can say

- "JARVIS, open Google." / "Open Notepad."
- "What time is it?"
- "Set a timer for 10 minutes."
- "Remind me to call Mom at 5 PM."
- "Add buy milk to my task list." / "Show my tasks."
- "Check my battery." / "System info."
- "Play music." / "Next track."
- "Search the web for best pizza."

Sensitive actions ask first: opening a website outside the usual list, and clearing the task list.

## Voice input in the desktop app

- The microphone button and "Hey JARVIS" commands use Windows Speech Recognition on the PC through a fixed PowerShell speech worker in the Electron main process. No audio goes to Google or to the AI service; only the recognized text goes to the local core.
- Windows needs an English speech recognizer (usually installed with the English language). If it is missing, JARVIS shows a notice and typed commands still work.
- In a web browser, voice input uses the browser Web Speech API, and some browsers send audio to their speech service. Computer control is off in a browser.

## Security

- The AI never chooses or runs an action. A fixed parser on the local core handles permitted desktop commands.
- The Windows host starts only allowlisted apps from fixed install paths, opens only validated http(s) addresses, and uses fixed PowerShell scripts for the battery, media keys, and local speech recognition (fixed `listen`/`quit` inputs, no user text). It never runs a shell command built from your text.
- In a web browser, computer control is off. Desktop commands get an honest "needs the desktop app" reply.

## Notes

- Launching apps, battery readings, media keys, and computer control need the Windows desktop app.
- Speech recognition and speech output were checked on the build machine with fake Windows workers and a fake desktop bridge. Real Windows Speech Recognition audio and the installer could not be tested on that Linux machine.
- The wake-word model `hey_jarvis_v0.1.onnx` is CC BY-NC-SA 4.0 (non-commercial). See `frontend/public/wakeword/NOTICE.txt` inside the ZIP.
- API keys stay in `backend\.env` (or Windows environment variables for the installed app). No keys are in the ZIP.
- The full guide is `README.md` inside the ZIP.
