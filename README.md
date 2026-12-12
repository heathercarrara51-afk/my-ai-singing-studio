# My AI Singing Studio

A mobile-friendly web/PWA starter for a personal AI singing voice studio.

## What works in this starter
- Responsive studio interface for phone and desktop
- Record a singing sample in the browser (microphone permission required)
- Upload an existing audio sample
- Enter lyrics and select a vocal workflow
- Installable PWA shell (manifest + service worker)

## What is not connected yet
Voice cloning/training and audio generation require a model runtime and compute server.
The UI deliberately does not pretend to generate vocals until that backend is connected.
The next build stage will connect an RVC-based personal voice-conversion pipeline and a
separate singing-generation pipeline. Use only recordings you own or have permission to use.

## Run locally
The frontend is static:
- Open `frontend/index.html` in a modern browser, or serve the `frontend` folder:
  `python -m http.server 8080 --directory frontend`
- Visit `http://localhost:8080`

Optional API scaffold:
- `cd backend`
- `python -m venv .venv`
- Activate the environment
- `pip install -r requirements.txt`
- `uvicorn main:app --reload`

The API currently exposes health/status routes and clearly returns `not_configured` for
model operations until the voice model is installed and configured.
