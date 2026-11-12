# Desktop AI Assistant: Project Documentation

> Complete record of what the team built, how it was built, which tools and libraries were used, where they came from, and what we learned.
> Academic project for the Artificial Intelligence course. Team of three.

**Repository:** `ali-hassnain-se/Academic-Projects` (folder `desktop-ai-assistant`)
**Platform:** Windows 10/11
**Language:** Python 3.12

---

## Table of contents

1. [Project overview](#1-project-overview)
2. [Team and responsibilities](#2-team-and-responsibilities)
3. [How we planned and organised the work](#3-how-we-planned-and-organised-the-work)
4. [Tools we used and where they came from](#4-tools-we-used-and-where-they-came-from)
5. [Python libraries and why we chose them](#5-python-libraries-and-why-we-chose-them)
6. [Architecture](#6-architecture)
7. [Implementation, module by module](#7-implementation-module-by-module)
8. [AI concepts applied](#8-ai-concepts-applied)
9. [Testing](#9-testing)
10. [Packaging and release](#10-packaging-and-release)
11. [Documentation and presentation material](#11-documentation-and-presentation-material)
12. [Problems we met and how we solved them](#12-problems-we-met-and-how-we-solved-them)
13. [Design decisions](#13-design-decisions)
14. [Known limitations](#14-known-limitations)
15. [Future work](#15-future-work)
16. [Lessons learned](#16-lessons-learned)
17. [How to rebuild the project from zero](#17-how-to-rebuild-the-project-from-zero)
18. [Glossary](#18-glossary)

---

## 1. Project overview

### 1.1 The problem

When a student is coding in VS Code, watching a lecture in a browser, or solving a LeetCode problem, a question comes up many times a day. Asking an AI normally means: copy the text, open a browser tab, paste it, explain the context again, read the answer, and switch back. Every switch breaks concentration.

### 1.2 The solution

**Desktop AI Assistant** is a small Windows application that lives on the screen instead of in a browser tab. The user presses a global hotkey (`Ctrl+Space`) or double-clicks a floating bubble, and a compact chat window opens on top of whatever they are doing. The assistant already knows the selected text and which application is in use.

### 1.3 Main features

| Feature | Description |
|---|---|
| Global hotkey | `Ctrl+Space` (configurable in Settings) opens or closes the assistant from any app |
| Floating bubble and tray icon | Always available; double-click the bubble to open the chat; tray menu has Open, Settings, Exit |
| Explain selected text | Select text in any app, press the hotkey, the text is captured and explained |
| Explain screen | One click hides the assistant, takes a screenshot and sends it to the AI |
| Context awareness | Detects the active application (VS Code, browser, other) and chooses a coding, study or general answer style |
| Streaming answers | Text appears word by word while the model is still generating |
| Cloud and local AI | Google Gemini online; automatic fallback to Ollama (local model) when Gemini is not available |
| Chat history | Every chat is saved locally in SQLite and can be reopened |
| Secure API key | Stored in Windows Credential Manager, never in code or in a settings file |
| Themes | Dark and light, switchable in Settings |
| Start with Windows | Optional auto-start through the Windows registry |
| Installer | One-click installer built with PyInstaller and Inno Setup |

### 1.4 Goals and scope

- Build a real, installable desktop application, not only a script.
- Apply AI concepts from the course in a working product: large language models, streaming, prompt engineering, context awareness, multimodal input and local models.
- Practise professional teamwork with GitHub: issues, branches, pull requests, reviews.
- Ship a first release with an installer, a README and documentation.

---

## 2. Team and responsibilities

| Member | Role | Main areas |
|---|---|---|
| **Member A: Nafees** | GUI | Chat window, floating bubble, tray icon, settings window, history panel, themes, assets |
| **Member B: Hamza** | Backend | Gemini and Ollama clients, prompts, errors, SQLite history, API key storage |
| **Member C: Rana Ali Hassnain** | System integration, repository owner, testing, documentation, release | Hotkey, selected-text capture, screenshot, active-app detection, auto-start, entry point (`main.py`), tests, installer, GitHub setup, documentation |

The three areas meet through clear interfaces, so each member could work without waiting for the others (see section 6.3).

---

## 3. How we planned and organised the work

### 3.1 Roadmap

The project was planned as a one-month roadmap (`ROADMAP.md`). Work was split into three parallel tracks, one per member, with separate task lists in `docs/MEMBER_A_GUI.md`, `docs/MEMBER_B_BACKEND.md` and `docs/MEMBER_C_SYSTEM_OWNER.md`. A step-by-step guide for the owner is in `docs/MEMBER_C_HOWTO.md`.

### 3.2 GitHub workflow

| Practice | How we used it |
|---|---|
| Issues | Every task became a GitHub Issue with labels |
| Project board | Issues were tracked on a board (To do, In progress, Done) |
| Feature branches | One branch per task; nobody committed directly to `main` |
| Pull requests | Every change went through a PR with a description |
| Code review | Another member reviewed and approved before merging |
| Merge method | Squash merge, then delete the branch |
| Branch protection | `main` was protected so it could only change through reviewed PRs |
| Commit messages | `type(area): message`, for example `feat(system): add global hotkey listener` |
| Templates | Bug report issue template in `.github/ISSUE_TEMPLATE/bug_report.md` |
| `.gitignore` | Excludes virtual environments, caches, build output and secrets |

Typical flow for one task:

```bash
git checkout main
git pull
git checkout -b feat/short-task-name
# write code, test it
git add .
git commit -m "feat(system): short description"
git push -u origin feat/short-task-name
# open a Pull Request on GitHub, get a review, squash and merge, delete the branch
git checkout main
git pull
```

### 3.3 Shared interfaces

To avoid blocking each other, the team agreed on interfaces early:

- The GUI calls one AI function (`assistant.ai.client.ask`) and receives streamed chunks.
- The GUI calls storage functions for history and the API key.
- The system layer exposes small functions (`get_selected_text`, `get_active_app`, `take_screenshot`) and a Qt-friendly `HotkeyManager`.

### 3.4 Working environment

- Everyone developed on Windows in VS Code.
- The repository was cloned to a Windows drive and opened with `code .` from Git Bash.
- A separate WSL copy caused confusion several times, because Windows-only features (hotkey, screenshot, overlay) cannot run in WSL. The rule we settled on: **run and test the app on Windows only**.

---

## 4. Tools we used and where they came from

### 4.1 Development tools

| Tool | Purpose | Where to get it |
|---|---|---|
| Python 3.12 | Programming language and runtime | https://www.python.org/downloads/ (tick "Add python.exe to PATH") |
| Git for Windows (includes Git Bash) | Version control | https://git-scm.com/download/win |
| Visual Studio Code | Code editor | https://code.visualstudio.com/ |
| GitHub | Hosting, issues, board, pull requests, releases | https://github.com/ |
| WSL (Windows Subsystem for Linux) | Used early for Linux-style commands and file creation; not used to run the app | Built into Windows |
| pip and `venv` | Package installation and isolated environment | Included with Python |

### 4.2 AI services and tools

| Tool | Purpose | Where to get it |
|---|---|---|
| Google Gemini API | Cloud AI model | Free key from https://aistudio.google.com/apikey |
| Ollama | Runs AI models locally (offline mode) | https://ollama.com/download |
| Ollama model, for example `llama3.2` | The local model | `ollama pull llama3.2` |

### 4.3 Build and release tools

| Tool | Purpose | Where to get it |
|---|---|---|
| PyInstaller | Turns the Python app into a Windows program (one-folder build) | `pip install pyinstaller` |
| Inno Setup | Builds the installer `.exe` from `installer/setup.iss` | https://jrsoftware.org/isdl.php |
| Pillow | Used by `installer/make_icon.py` to create `assets/logo.png` and `assets/icon.ico` | `pip install Pillow` |
| GitHub Releases | Publishing the installer for download | Repository > Releases |

### 4.4 Testing and inspection tools

| Tool | Purpose |
|---|---|
| `pytest` | Automatic tests |
| Windows Task Manager > Startup apps | Verifying auto-start status |
| Registry Editor (`regedit`) | Checking the `Run` key written by auto-start |
| Windows Credential Manager | Checking where the API key is stored |
| Several laptops | Compatibility testing (`docs/MULTI_LAPTOP_TEST.md`) |

### 4.5 Documentation and presentation tools

| Tool | Purpose | Where to get it |
|---|---|---|
| Markdown | README and all documents | Any editor |
| Mermaid | Architecture diagrams in `docs/architecture.md` | Rendered by GitHub |
| OBS Studio | Screen recording for the demo video | https://obsproject.com/ |
| Presentation slides | 11-slide deck for the final presentation | Built with Claude (Slides) |
| Windows Clipchamp or Photos app | Trimming the demo video | Built into Windows 11 |

---

## 5. Python libraries and why we chose them

All libraries are listed in `requirements.txt` and installed with `pip install -r requirements.txt`.

| Library | Used for | Why this one |
|---|---|---|
| **PySide6** | GUI (windows, bubble, tray, themes, threads) | Official Qt for Python, with a licence suited to open-source and academic use. An earlier draft used PyQt6, and the project was moved to PySide6 |
| **google-genai** | Google Gemini API, including streaming and image input | Official Google SDK |
| **ollama** (HTTP API) | Local model fallback | Simple local server, no key or internet needed |
| **keyring** | Saving the API key in Windows Credential Manager | Keeps the secret out of files and Git |
| **pynput** | Global hotkey listener and simulated `Ctrl+C` | Works system-wide on Windows |
| **pyperclip** | Reading and restoring the clipboard | Small and reliable |
| **mss** | Fast screenshots | Pure Python, no extra dependencies |
| **Pillow** | Image handling (resize, PNG) and icon generation | Standard imaging library |
| **pywin32** | Finding the active window and its process | Direct access to Windows APIs |
| **psutil** | Getting the process name for the active window | Cross-check of the process behind the window |
| **sqlite3** (standard library) | Chat history | No installation, one local file |
| **winreg** (standard library) | Start with Windows (`HKCU\...\Run`) | Per-user, no administrator rights needed |
| **pytest** | Automatic tests | Simple and standard |

---

## 6. Architecture

### 6.1 Request flow

```
Hotkey (Ctrl+Space)  or  bubble double-click  or  "Explain screen" button
        |
        v
Capture layer (system):  active app  +  selected text  or  screenshot
        |
        v
Chat window (GUI)  ->  worker thread  ->  AI client
                                           |-- Gemini (online)
                                           |-- Ollama (fallback)
        |
        v
Streamed chunks shown word by word  ->  chat saved to SQLite history
```

### 6.2 Threading model

- The **hotkey listener** (`pynput`) runs on its own background thread. It must not touch the GUI directly. `HotkeyManager` converts the callback into a Qt `Signal`, which Qt delivers safely on the main thread.
- The **AI call** runs in a `QThread` worker (`AIWorker`). It emits `chunk`, `finished_response` and `error_occurred` signals, so the window never freezes while waiting for the model.

### 6.3 Folder structure

```
desktop-ai-assistant/
├── main.py                    # entry point and controller
├── requirements.txt
├── pytest.ini                 # pythonpath = . , testpaths = tests
├── assistant/
│   ├── config.py              # defaults: hotkey, model, window sizes
│   ├── paths.py               # resource_path(), settings_file()
│   ├── ui/                    # bubble, chat window, history panel, settings, tray, workers
│   ├── ai/                    # AI client, Gemini provider, Ollama provider, prompts, errors
│   ├── storage/               # API key (keyring), SQLite history
│   └── system/                # hotkey, capture, active app, auto-start
├── tests/                     # automatic tests
│   └── manual/                # scripts for trying features by hand on Windows
├── docs/                      # architecture, testing checklist, guides, images
├── assets/                    # logo and icon
└── installer/                 # make_icon.py, build.bat, setup.iss
```

---

## 7. Implementation, module by module

### 7.1 Entry point: `main.py`

- Creates the `QApplication` and sets `setQuitOnLastWindowClosed(False)` so the app keeps running in the tray when the chat is closed.
- **Single instance:** uses `QLockFile` in the temp folder, so auto-start plus a manual start never run two copies.
- Loads the saved hotkey from `settings.json`, otherwise uses `DEFAULT_HOTKEY`.
- Creates `HotkeyManager`, `ChatWindow`, `Bubble` and `SystemTray`, and places the bubble at the right edge of the screen.
- A `Controller` object connects everything:
  - `bubble.double_clicked` opens the chat.
  - `chat.screen_requested` starts the screenshot flow.
  - `hotkeys.triggered` runs `on_hotkey`.
- **`on_hotkey`:** if the chat is visible and active, it hides it. Otherwise it first captures the active app and the selected text **before** showing the window (otherwise our own window would take the focus), picks the context mode, shows the chat and, if text was selected, sends `Explain this:` plus the text (limited to 4000 characters).
- **`explain_screen`:** hides the chat and bubble, waits 300 ms with a timer, takes the screenshot, shows the windows again and submits the image with the mode `screen`.

### 7.2 System layer: `assistant/system/` (Member C)

**`hotkey.py`**
- `to_pynput_combo()` converts text such as `ctrl+space` into the format `pynput` expects.
- `register_hotkey()` and `stop_hotkey()` start and stop the global listener.

**`hotkey_manager.py`**
- A `QObject` with a `triggered` signal. `register(combo)` returns `True` or `False`, so the Settings window can report "Hotkey unavailable or already in use".

**`capture.py`**
- `get_selected_text()`:
  1. Waits until the modifier keys of the hotkey (Shift, Ctrl, Alt, Space) are physically released, using `GetAsyncKeyState`. Without this, the simulated `Ctrl+C` is mixed with the user's still-pressed keys and copies nothing.
  2. Puts a unique **marker** on the clipboard, simulates `Ctrl+C`, and checks whether the clipboard changed. If it did not, nothing was selected.
  3. Tries twice, then **restores** the user's original clipboard content.
- `get_active_app()` finds the foreground window, reads its process name (pywin32 and psutil) and `classify_app()` maps it to `vscode`, `browser` or `other`. It never raises an exception and must be called **before** the chat window is shown.
- `take_screenshot(max_width=1600)` captures the primary monitor with `mss`, resizes it to at most 1600 px wide and returns PNG bytes.

**`autostart.py`**
- Writes or removes a value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, using `pythonw.exe` (no console window) and the path of `main.py` taken from `__file__`. Per-user, so no administrator rights are needed. Windows still lets the user disable the entry in Task Manager.

**`paths.py`**
- `resource_path()` finds bundled files both when running from source and from the PyInstaller build. `settings_file()` returns the per-user settings file location.

### 7.3 GUI layer: `assistant/ui/` (Member A, wired by Member C)

- **Chat window:** header buttons (Explain screen, History, Settings, New chat), message bubbles for user and assistant, streaming updates, dark and light themes, `Esc` closes the window, chats are saved to history.
- **Bubble:** small always-on-top floating button; double-click opens the chat.
- **Tray:** icon with Open, Settings and Exit.
- **History panel:** lists saved chats and reopens one through `load_chat`.
- **Settings window:** theme, Gemini API key (saved to Credential Manager), Gemini model choice, Start with Windows, and hotkey choice (`Ctrl + Space`, `Ctrl + Shift + Space`, `Ctrl + Alt + A`). Non-secret settings are written to `settings.json`.
- **`workers.py`:** `AIWorker(QThread)` that calls `assistant.ai.client.ask` and streams chunks to the window.

### 7.4 Backend layer: `assistant/ai/` and `assistant/storage/` (Member B)

- **AI client:** one entry point `ask(...)` used by the GUI. It prefers Gemini and falls back to Ollama when Gemini cannot be used (no key, no internet, request limit).
- **Gemini provider:** uses `google-genai` with streaming, and accepts an image for "Explain screen".
- **Ollama provider:** talks to the local Ollama server.
- **Prompts:** one system instruction per mode (`coding`, `lecture`/study, `general`, `screen`). `pick_mode(app_name)` maps the active app to a mode.
- **Errors:** friendly messages for missing key, invalid key, rate limit and no internet.
- **History:** SQLite database at `%LOCALAPPDATA%\DesktopAIAssistant\history.db` with functions to save, list and load chats.
- **API key:** `save_api_key` and `get_api_key` use `keyring` (Windows Credential Manager).

---

## 8. AI concepts applied

| Concept | Where it appears in the project |
|---|---|
| **Large language model (LLM)** | Gemini answers questions in natural language |
| **Streaming** | Chunks from the model are shown as they arrive, so the answer feels fast |
| **Prompt engineering** | A different system instruction for coding, study, general and screen modes |
| **Context awareness** | The active application decides which mode is used; selected text is added as context |
| **Multimodal input** | A screenshot and a text question are sent to the model together |
| **Local models** | Ollama runs a model on the laptop: works offline and the text stays on the machine |
| **Graceful degradation** | If the cloud model is unavailable, the system switches to the local model instead of failing |

---

## 9. Testing

### 9.1 Automatic tests

```bash
python -m pytest
```

`pytest.ini` sets `pythonpath = .` and `testpaths = tests`, so tests can import the `assistant` package. Tests cover the logic that does not need a screen: hotkey string conversion, app classification, path helpers, and similar pure functions.

### 9.2 Manual test scripts (Windows only)

Located in `tests/manual/`:

```bash
python tests/manual/check_env.py       # checks that all packages and Windows features are available
python -m tests.manual.try_hotkey      # try the global hotkey
python -m tests.manual.try_capture     # try selected-text capture
python -m tests.manual.try_screen      # try screenshot and active-app detection
python -m tests.manual.try_autostart   # try Start with Windows
```

### 9.3 Manual checklist and multi-laptop test

- `docs/TESTING.md` is a checklist for the whole app: hotkey in several apps, selected text, screenshot, themes, history, settings, auto-start, tray, offline mode, installer.
- `docs/MULTI_LAPTOP_TEST.md` is a report template for testing the installer on other laptops (clean Windows, antivirus warnings, different screen sizes).

### 9.4 Bug tracking

Bugs were reported through the GitHub bug report template (steps, expected result, actual result, Windows version) and labelled by severity.

---

## 10. Packaging and release

### 10.1 Build steps

1. **Icon:** `python installer/make_icon.py` creates `assets/logo.png` and `assets/icon.ico` with Pillow.
2. **Program:** `installer\build.bat` runs PyInstaller in one-folder mode and writes the result to `dist/`. `installer\build.bat debug` builds a version with a console window, which is useful to read errors.
3. **Installer:** open `installer/setup.iss` in Inno Setup and compile. It creates a per-user installer with Start menu entry, uninstaller and an optional "Start with Windows" task.
4. **Release:** on GitHub, create a Release, attach `DesktopAIAssistant-Setup.exe` and write the release notes.

### 10.2 Important packaging notes

- The installer is **not code-signed**, so Windows SmartScreen shows "Windows protected your PC" (click More info, then Run anyway) and some antivirus tools may warn, because the app listens for a global keyboard shortcut.
- Files such as the icon must be found with `resource_path()`, not with relative paths, or they are missing in the built program.
- All imports must match the installed GUI library. An early build failed with `No module named PyQt6` because an old `main.py` still imported PyQt6 while the project used PySide6.

### 10.3 Where the app stores data

| Data | Location |
|---|---|
| Chat history | `%LOCALAPPDATA%\DesktopAIAssistant\history.db` |
| Settings (theme, hotkey, model, startup) | `settings.json` in the user's config folder |
| Gemini API key | Windows Credential Manager |
| Auto-start entry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| Single-instance lock | Temporary folder, `DesktopAIAssistant.lock` |

---

## 11. Documentation and presentation material

| Item | Purpose |
|---|---|
| `README.md` | Project front page: features, screenshots, installer and source installation, Gemini key guide, Ollama guide, usage, troubleshooting, limitations, future work, team |
| Root `README.md` of `Academic-Projects` | Overview of the repository |
| `docs/architecture.md` | Diagrams and explanation of the design |
| `docs/TESTING.md`, `docs/MULTI_LAPTOP_TEST.md` | Testing checklist and report |
| `docs/MEMBER_*.md`, `ROADMAP.md` | Planning documents |
| `docs/images/` | Screenshots used in the README (`hero.png`, `chat-window.png`, `explain-selection.png`, `explain-screen.png`, `settings.png`, `chat-history.png`, `themes.png`) |
| Demo video | 2 to 3 minutes, recorded with OBS Studio from a prepared script |
| Presentation | 11 slides: problem, solution, features, demo, architecture, AI concepts, challenges, team, limitations, Q&A |

---

## 12. Problems we met and how we solved them

| # | Problem | Cause | Solution |
|---|---|---|---|
| 1 | `pip install` failed with "externally-managed-environment" | System Python on Linux/WSL does not allow global installs | Create and use a virtual environment (`python -m venv venv`) |
| 2 | `pytest` could not import `assistant` | Project root was not on the Python path | Added `pytest.ini` with `pythonpath = .` and used `python -m pytest` |
| 3 | `Activate.ps1` failed in Git Bash | Wrong activation script for that shell | In Git Bash use `source venv/Scripts/activate` |
| 4 | Test file missing in one terminal | The file was created in the WSL copy while the terminal used the Windows copy | Work in one copy only (Windows), recreate the file there |
| 5 | `git pull` failed: untracked files would be overwritten | A local copy of a file already existed in the repository | Delete the local copy, then pull |
| 6 | Tests failed in WSL with missing `keyring` | Packages were installed only in the Windows environment | Install requirements inside the environment actually used |
| 7 | Built `.exe` crashed with `No module named PyQt6` | Old `main.py` used PyQt6 | Rewrote the entry point and the glue code for PySide6 |
| 8 | Chat showed `WinError 10061` | No Gemini key saved, and the Ollama fallback was not running | Save the key in Settings; improve the error text; Ollama must run for fallback |
| 9 | "Explain this" received no text | The user's hotkey keys were still down when `Ctrl+C` was simulated | Wait for key release, use a clipboard marker, retry, restore the clipboard |
| 10 | History button showed nothing | The panel imported a module that did not exist | Rewrote it to use `assistant.storage.history` |
| 11 | Our window appeared in "Explain screen" | The window was still visible during the capture | Hide the chat and bubble, wait 300 ms, then capture |
| 12 | Active app was wrong | The check ran after our window took the focus | Detect the active app before showing the chat |
| 13 | Hotkey callback crashed the GUI | It runs on a background thread | Convert to a Qt signal in `HotkeyManager` |
| 14 | `vim` opened during a merge commit | Git opens an editor for the merge message | Press `Esc`, type `:wq`, Enter |
| 15 | A commit was made directly on `main` | Branch rule was not followed | Move the commit to a new branch (`git checkout -b`), reset local `main` to `origin/main` |
| 16 | VS Code terminal behaved like Linux | VS Code was connected to WSL | Open the Windows copy with `code .` from Git Bash |
| 17 | Auto-start did not work after enabling | The user had disabled the app in Task Manager > Startup | Re-enable it there; Windows does not let apps override this |

---

## 13. Design decisions

| Decision | Reason |
|---|---|
| Python and PySide6 instead of a web or Electron app | Fastest route to a native overlay with global hotkeys, within the course's Python focus |
| Gemini as the main model | Free tier, streaming, image input, simple SDK |
| Ollama as fallback | Offline use and privacy; shows the idea of local models |
| `keyring` for the API key | A key in a file can leak through Git; Credential Manager is protected by the user's Windows account |
| SQLite for history | One local file, no server, part of Python |
| Hotkey listener on a background thread plus Qt signal | The GUI toolkit is not thread-safe |
| Capture selected text through the clipboard | The only method that works across almost all Windows applications |
| Per-user auto-start in HKCU | No administrator rights needed |
| One-folder PyInstaller build | Starts faster and is more reliable than one-file mode |
| Per-user installer | No administrator prompt, easier for students |
| Pull requests and branch protection | Practise real team workflow and keep `main` working |

---

## 14. Known limitations

- Windows only (hotkey, screenshot, active-window detection and auto-start use Windows APIs).
- Gemini needs internet and is limited by the free-tier quota.
- The AI does **not remember earlier messages** of the same chat; each question is answered on its own.
- Answers are shown as **plain text**: no Markdown formatting and no code-block copy button yet.
- The Gemini model chosen in Settings may not change which model is used.
- The installer is not code-signed, so SmartScreen and some antivirus tools show a warning.
- The hotkey does not work over applications running as Administrator.
- "Start with Windows" cannot override the user's choice in Task Manager.
- "Explain screen" captures the primary monitor only; DRM-protected content appears black.
- Ollama models are slower and less accurate than Gemini, and image questions need a vision model.

---

## 15. Future work

- Conversation memory inside a chat
- Markdown and code-block rendering with a copy button
- Voice input (speech to text)
- Screenshot of one window or a selected region
- Working model selection and a provider choice in Settings
- More context modes (PDF reader, code review, email)
- Code-signed installer and automatic updates
- macOS and Linux support
- More AI providers

---

## 16. Lessons learned

**Technical**
- GUI code must stay on the main thread; everything slow or blocking (hotkey, network) belongs in another thread and talks back through signals.
- Real-world input handling is fragile: simulating `Ctrl+C` fails if physical keys are still down, so timing and restoring state (the clipboard) matter.
- Test on a real Windows desktop; WSL cannot reproduce overlay, hotkey and screenshot behaviour.
- A program that works from source can still fail after packaging, so build and test the installer early.

**Teamwork**
- Agreeing on small, clear interfaces first lets three people work in parallel.
- Issues, branches and reviewed pull requests caught mistakes early and kept `main` stable.
- One shared working environment (Windows only) avoids many "works on my machine" problems.

**Process**
- Write documentation while building, not only at the end.
- Record known limitations honestly; they are easier to defend than hidden ones.

---

## 17. How to rebuild the project from zero

1. **Install:** Python 3.12, Git for Windows, VS Code (links in section 4).
2. **Get the code**
   ```bash
   git clone https://github.com/ali-hassnain-se/Academic-Projects.git
   cd Academic-Projects/desktop-ai-assistant
   ```
3. **Create the environment and install packages**
   ```bash
   python -m venv venv
   source venv/Scripts/activate        # Git Bash
   pip install -r requirements.txt
   ```
4. **Check the setup:** `python tests/manual/check_env.py`
5. **Get a Gemini key** at https://aistudio.google.com/apikey and save it in the app under Settings.
6. **Optional offline mode:** install Ollama, then `ollama pull llama3.2` and keep Ollama running.
7. **Run:** `python main.py`, then press `Ctrl+Space`.
8. **Run the tests:** `python -m pytest`
9. **Build the installer:** `python installer/make_icon.py`, then `installer\build.bat`, then compile `installer/setup.iss` with Inno Setup.
10. **Publish:** create a GitHub Release and attach `DesktopAIAssistant-Setup.exe`.

---

## 18. Glossary

| Term | Meaning |
|---|---|
| **LLM** | Large language model, an AI trained on large amounts of text |
| **Gemini** | Google's family of AI models |
| **Ollama** | Tool that runs AI models on your own computer |
| **Streaming** | Receiving and showing an answer piece by piece while it is generated |
| **Prompt engineering** | Writing instructions that guide how a model answers |
| **Multimodal** | Accepts more than one kind of input, such as text and an image |
| **Context awareness** | Adapting behaviour to the situation, here the active application |
| **Global hotkey** | A keyboard shortcut that works in every application |
| **Qt / PySide6** | Toolkit and Python binding used to build the windows |
| **Signal** | Qt's thread-safe way to send an event from one object or thread to another |
| **QThread** | Qt's thread class; used so AI calls do not freeze the window |
| **SQLite** | A small database stored in a single file |
| **Credential Manager** | Windows' protected storage for secrets such as passwords and keys |
| **PyInstaller** | Tool that packages a Python program into a Windows program |
| **Inno Setup** | Tool that builds a Windows installer |
| **Pull Request (PR)** | A proposal to merge a branch into `main`, reviewed by teammates |
| **Branch protection** | GitHub rule that prevents direct changes to `main` |
| **Squash merge** | Merge that combines all commits of a PR into one |
| **WSL** | Windows Subsystem for Linux |