# Nova-DesktopAssistant
Nova --- AI Virtual Assistant
Nova is a Python-based desktop virtual assistant built with
CustomTkinter. It brings chat, voice interaction, reminders, notes,
weather lookups, email utilities, and selected Windows desktop commands
into one desktop application.
Project status: Work in progress

Nova is not currently in a fully working/stable state. Some
integrations and environment dependencies still need troubleshooting.
This repository is being shared to document the project, its
architecture, and its ongoing development.

Features
- Desktop chat interface built with CustomTkinter.
- AI chat integration through an OpenRouter-compatible
  chat-completion client.
- Command handling for supported local tasks, separate from
  general AI chat.
- Local chat and notes storage using SQLite.
- Voice input using SpeechRecognition.
- Text-to-speech using Edge TTS, with audio playback handled
  through pygame.
- Reminders and scheduled tasks using APScheduler.
- Weather lookup through an external weather service.
- Email functionality using SMTP.
- Windows desktop commands for supported system actions.
Some features may be unavailable until their dependencies and
configuration are set up correctly.
Tech Stack
  Area                Technology
  Language            Python
Desktop UI          CustomTkinter
AI integration      OpenRouter-compatible API / OpenAI Python SDK
Database            SQLite
Voice recognition   SpeechRecognition, PyAudio
Text-to-speech      Edge TTS
Audio playback      pygame
Scheduling          APScheduler
HTTP requests       requests
Email               SMTP
Project Structure
The project is organized into modules so that the interface, AI
functionality, command routing, and integrations can be maintained
separately. The main areas include:
Nova/
├── ai/                 # AI engine and model communication
├── commands/           # Individual assistant commands
├── core/               # Assistant orchestration and command routing
├── docs/               # Project documentation and audit notes
├── .env.example        # Example environment configuration
├── .gitignore
├── requirements.txt
└── ...
The exact files and folders may change as development continues.
Getting Started
1. Clone the repository
git clone <your-repository-url>
cd <repository-folder>
2. Create a virtual environment
python -m venv .venv
Activate it on Windows:
.venv\Scripts\activate
3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
Some packages---particularly audio-related packages---may require
additional system setup or a compatible prebuilt wheel on Windows.
4. Configure environment variables
Copy .env.example to .env and fill in the values for the
integrations you want to use.

Typical configuration keys include:
OPENROUTER_API_KEY=
EMAIL_ADDRESS=
EMAIL_PASSWORD=
Add any weather-service key required by your local configuration. Do not
commit .env or put API keys, passwords, or other secrets in source
code.
5. Run the application
Run the project's desktop application entry-point script from the
repository root. The entry-point filename may differ depending on the
current version of the project.
Current Development Notes
Nova is under active development. During environment testing, the
following issues have been identified and may need to be resolved before
all features work:
- Audio input may fail if PyAudio is not installed or cannot load
  correctly.
- Audio playback may be unavailable if pygame fails to import.
- AI features require a valid OPENROUTER_API_KEY and a working AI
  client installation.
- Email features require valid SMTP credentials supplied through
  environment variables.
- Python package wheels must match the installed Python version and
  platform. In particular, packages built for CPython 3.11 are not
  interchangeable with CPython 3.12.
- Optional integrations may fail independently; missing API keys
  should not prevent unrelated parts of the application from starting.
These are known development issues, not a claim that every installation
will encounter them.
Security
- Keep credentials in a local .env file.
- Never commit .env, API keys, email passwords, tokens, or other
  secrets.
- If a credential was ever committed to a public or shared repository,
  rotate it immediately---even after deleting it from the latest
  commit.
- Review .gitignore before pushing the project.
Roadmap
- [ ] Stabilize dependency installation on Windows and Python 3.12.
- [ ] Fix and verify microphone input.
- [ ] Fix and verify audio playback and text-to-speech.
- [ ] Verify AI chat configuration and error handling.
- [ ] Test SQLite chat and notes persistence.
- [ ] Test reminders, weather, and email integrations.
- [ ] Improve setup instructions and add screenshots.
- [ ] Add automated tests and usage documentation.
Contributing
This is a personal learning and development project. Suggestions, bug
reports, and improvements are welcome. Since the project is still being
stabilized, please mention your operating system and Python version when
reporting setup issues.
Disclaimer
Nova is an experimental personal project. Features that depend on
external APIs, credentials, operating-system commands, or audio hardware
may not work in every environment.
Built with Python.
