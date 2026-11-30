# Text to Audio Converter (Offline Voice Cloning)

A free, fully offline desktop app that converts text (typed or from a `.txt`
file) into a `.wav` audio file, spoken in a single bundled reference voice
using [ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox)
voice cloning. No paid APIs, no internet needed after the first model
download.

## How it works

- You type or load text in the app.
- The reference voice at `assets/reference_voice/reference.wav` is used
  automatically — the user never picks a voice.
- Long text is split into sentence-sized chunks, each chunk is generated
  separately, silence is trimmed from the start/end of every chunk, and
  chunks are joined with a very short (80ms) natural gap instead of dead
  air — so playback has no awkward delays or pauses.
- The result is saved as a single `.wav` file wherever you choose.

## Project layout

```
TextToAudioConverter/
├── main.py                     # entry point
├── requirements.txt
├── core/
│   └── tts_engine.py           # model loading, chunking, silence trimming
├── ui/
│   └── main_window.py          # PyQt6 window + background worker thread
├── assets/
│   └── reference_voice/
│       └── reference.wav       # <-- YOU add this (see its README.txt)
├── build_installer.bat         # Windows: builds a single .exe
└── build_installer.sh          # macOS/Linux: builds a single binary
```

## Setup (all free / open-source)

**Step 1 — Install Python 3.10+** if you don't already have it.

**Step 2 — (Recommended) create a virtual environment**
```
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux
```

**Step 3 — Install the libraries**
```
pip install chatterbox-tts torch torchaudio soundfile numpy PyQt6 pyinstaller
```

**Step 4 — Download the model (one-time, ~500MB, then cached offline)**
```
python -c "from chatterbox.tts import ChatterboxTTS; ChatterboxTTS.from_pretrained('cpu')"
```
The app also triggers this download automatically the first time you click
"Convert to Audio," so this step is optional but lets you do the download
up front.

**Step 5 — Add your reference voice**
Place a clean 10-20 second WAV recording at:
```
assets/reference_voice/reference.wav
```
See `assets/reference_voice/README.txt` for recording tips. Only use a
voice you own or have explicit permission to clone.

**Step 6 — Run the app**
```
python main.py
```
Type text (or click "Load Text File" for a `.txt`), click
"Convert to Audio," choose where to save, and wait for the status bar to
say "Done."

## Building a standalone installer/.exe

Windows:
```
build_installer.bat
```
macOS/Linux:
```
chmod +x build_installer.sh
./build_installer.sh
```
Both bundle the UI code and reference voice into one binary in `dist/`.
The chatterbox model itself is downloaded to the Hugging Face cache on
first run on the target machine (not bundled into the exe, to keep it
small) — after that first run it works fully offline.

## Notes / troubleshooting

- **GPU optional**: the app auto-uses CUDA if available, otherwise CPU.
  CPU works fine but is slower — expect a few seconds per sentence.
- **First run is slow**: that's the one-time ~500MB model download; every
  run after is offline.
- **Changing the reference voice**: just replace
  `assets/reference_voice/reference.wav` with a new recording.
- **Adjusting chunk size / gap length**: edit `MAX_CHUNK_CHARS` and
  `INTER_CHUNK_GAP_MS` at the top of `core/tts_engine.py`.
