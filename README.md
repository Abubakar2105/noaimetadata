# NoAIMetadata

NoAIMetadata checks images for AI-generation metadata and removes it. Upload a PNG or JPEG to see whether it carries AI parameters or C2PA content credentials, then download a cleaned copy with that metadata stripped.

## Features

- **Analyze**: upload an image and get back whether AI metadata was found, the detected sources and tools, the metadata fields, and a short summary.
- **Remove**: download a cleaned copy of the image with AI metadata removed, including generation parameters (for example Stable Diffusion or ComfyUI) and C2PA metadata. By default, standard metadata such as author, title and copyright is kept; pass `keep_standard=false` to drop it too.
- **Supported formats**: PNG, JPG and JPEG.
- **Metadata toolkit**: the Python package also contains helpers for extracting metadata, injecting metadata, and cloning metadata from one image to another, plus C2PA chunk detection, extraction and injection.
- **Frontend**: a Next.js site with the image analyzer, feature and how-it-works sections, an FAQ, and guide pages for specific metadata types (C2PA, Midjourney, Stable Diffusion, DALL-E, Gemini, ChatGPT, Adobe Firefly, Grok, Nano Banana, EXIF and AI labels).

## Tech stack

- Frontend: [Next.js](https://nextjs.org) (App Router), React, TypeScript, Tailwind CSS
- Backend: Python, FastAPI, Pillow, piexif, pydantic-settings
- Deployment: Vercel, with the Next.js app and the Python API as separate builds (`vercel.json` routes `/api/*` to the FastAPI app)

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/analyze` | Analyze an uploaded image (`file`) for AI metadata |
| `POST` | `/api/remove` | Return a cleaned image; optional query `keep_standard` (default `true`) |

The API docs are served at `/api/docs` when `ENVIRONMENT` is set to `development`.

## Project structure

```text
api/                 FastAPI app and metadata pipeline
api/index.py         API entry point and endpoints
api/services/        Service layer used by the endpoints
api/c2pa.py          C2PA metadata detection, extraction and injection
api/cleaner.py       AI metadata removal
api/extractor.py     Read-only metadata extraction
api/injector.py      Metadata writing
api/cloner.py        Metadata cloning between images
src/app/             Next.js pages (home, about, guides, privacy, terms)
src/components/      Analyzer UI and landing page sections
src/lib/             API client, guide content, SEO helpers
```

## Getting started

### Prerequisites

- Node.js and npm
- Python 3

### Install

```bash
npm install
pip install -r requirements.txt
```

### Run locally

Start the API on port 8000:

```bash
uvicorn index:app --app-dir api --reload --port 8000
```

In a second terminal, start the frontend:

```bash
npm run dev
```

In development, Next.js proxies `/api/*` to `http://localhost:8000`, so the analyzer talks to the local API. Open [http://localhost:3000](http://localhost:3000).

## Frontend scripts

| Script | What it does |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the frontend for production |
| `npm run start` | Start the production frontend |
| `npm run lint` | Run ESLint |
