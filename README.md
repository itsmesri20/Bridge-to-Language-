# Bridge-to-Language 🌉

An offline-first classroom learning prototype that helps students understand selected English/Hindi classroom content with Telugu text and audio support. It includes Teacher, Student and Coordinator demo workspaces.

## Open the prototype

Double-click `index.html` to open the prototype in Chrome or Edge. On GitHub, upload `index.html` and `README.md` to the main branch, then enable **Settings → Pages → Deploy from a branch → main / (root)** to get a live link.

## Main features

- Teacher, Student and Coordinator demo login (Teacher/Coordinator PIN: `1234`; Student: name only).
- Live classroom input and student preview. In **Live Class**, tap 🎙 Mic, speak an English or Hindi sentence, and it appears as a Telugu sentence on the student screen (and can be played aloud with 🔊). Mic recognition and sentence translation use the browser (Chrome/Edge) and need internet; prepared lesson sentences work offline.
- **Offline microphone speech recognition** using a local Faster-Whisper multilingual model (English or Hindi input).
- Five-level Bridge-to-Language learning progression.
- Prepared Shapes lesson, classroom phrasebook and English–Telugu word dictionary.
- Practice activity and local progress storage in the browser.
- Telugu voice playback on **Tap to play** / 🔊 buttons: uses the device Telugu (`te-IN`) voice if available, otherwise automatically plays an online Telugu voice, so sound works even when no Telugu voice is installed.
- Responsive interface for laptop and mobile browsers.

## Important: what “offline microphone” means

The microphone is recorded in the browser and sent only to the Python server running on the same computer (`127.0.0.1`). Faster-Whisper transcribes the audio locally; audio is not sent to an online speech API. The first setup needs internet once to install Python packages and download the speech model. After the model is cached, disconnecting the internet should not stop speech recognition. Keep the model cache on the computer.

The app's Telugu conversion is still a **prototype**: it first matches prepared lesson sentences, then uses an online translation service for other sentences, and falls back to a limited word glossary when offline. Teachers should review new translations. Speech recognition and translation are separate features. Telugu audio playback first tries a Telugu voice installed in the operating system/browser; if none exists it falls back to an online Telugu voice (internet needed for that fallback). For fully offline audio, install a Telugu (India) voice in the device's Text-to-speech settings. Keep the device volume on and tap once on the page so the browser allows sound.

## Requirements

- Windows 10/11, macOS or Linux computer.
- Python 3.10–3.12 recommended.
- Microphone and a modern browser (Chrome or Edge recommended).
- Internet for initial installation and one-time model download only.

## Run on Windows

1. Install Python 3.10–3.12 from <https://www.python.org/downloads/>. During setup, enable **Add Python to PATH**.
2. Download or clone this repository and open its folder in File Explorer.
3. Open Command Prompt in this folder.
4. Create and activate a virtual environment:

   ```bat
   py -3.11 -m venv .venv
   .venv\Scripts\activate
   ```

5. Install dependencies:

   ```bat
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. Start the app:

   ```bat
   python app.py
   ```

7. Open <http://127.0.0.1:5000> in Chrome or Edge. The first start downloads the multilingual `base` speech model. Wait for the model to finish loading. Allow microphone permission.
8. Open **Live Class**, choose English or Hindi, press **Start offline mic**, speak, and press **Stop and transcribe**. The recognized text is inserted into the teacher input box.
9. After the model has downloaded, test by disconnecting the internet and restarting `python app.py`. Keep the server terminal open while using the website.

## Run on macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

Then open <http://127.0.0.1:5000>.

## Model and performance

- Default model: `base` (multilingual; English and Hindi are selected in the UI).
- The model is downloaded once and cached by CTranslate2/Hugging Face tooling. Do not delete the cache if you need offline use.
- CPU transcription may take a little time, especially on older laptops. Speak in short sentences in a quiet place.
- For a faster/smaller model, set `BTL_WHISPER_MODEL=tiny`; recognition quality may decrease. For a larger model, `small` may improve recognition but needs more storage and processing time.

Windows example for a different model:

```bat
set BTL_WHISPER_MODEL=small
python app.py
```

## GitHub upload

1. Create a public or private GitHub repository named `Bridge-to-Language`.
2. Upload `index.html`, `app.py`, `requirements.txt`, and `README.md`.
3. Do **not** upload `.venv`, temporary audio, or downloaded model files; they are large and machine-specific.
4. Add a `.gitignore` file (provided) before committing.

## Project structure

```text
Bridge-to-Language/
├── index.html        # Frontend and classroom dashboards
├── app.py            # Local Flask API + offline speech recognition
├── requirements.txt  # Python dependencies
├── README.md         # Setup and usage guide
└── .gitignore
```

## Limitations / next steps

- This prototype has prepared lesson translations and a small glossary, not unrestricted English/Hindi-to-Telugu translation.
- Dashboard reports and coordinator data are illustrative demo content.
- Offline speech recognition is local after initial model download; a phone browser alone cannot run this Python server without a separate Android/local-server setup.
- A production classroom release should add teacher-reviewed lesson packs, stronger language coverage, privacy controls, classroom device testing and accessibility testing.

## License

Add a license of your choice before public distribution. The Faster-Whisper package and its model dependencies have their own licenses; review them before commercial use.
