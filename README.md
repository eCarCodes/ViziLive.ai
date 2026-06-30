# ViziLive.ai

**Precision animation for the images you already love.**

---

## What Is ViziLive.ai

ViziLive.ai is a free, web-based image-to-animation platform that lets anyone transform a still photo into a short, looping animation with surgical precision. Not a full video generator. Not a scene fabricator. Just clean, intentional motion applied exactly where you want it, on whatever image you bring.

Upload a photo, select what you want to move, describe the effect in plain language, and walk away with a polished looping animation ready for your phone wallpaper, your next aesthetic post, or whatever you had in mind. The whole process takes seconds, not sessions.

---

## The Problem

Most AI video tools treat every prompt like a film production brief. Ask them to gently sway the trees in your photo, and they will reimagine the entire scene. The outputs are technically impressive and practically useless for simple creative tasks. The gap between "I want this one thing to move" and "the AI rebuilt my image from scratch" is enormous, and nobody has closed it well.

---

## The Solution

ViziLive.ai is built around the opposite philosophy: keep everything still except the part that should move.

Using a combination of AI image detection, a region-selection tool similar to Pinterest's object lens, and a guided prompting layer, ViziLive.ai isolates the subject you care about and animates it with context-aware precision. The background stays sharp. The person stays still. The ocean, the leaves, the light, whatever you chose, moves exactly the way you described.

The result is a 5-second loop, vertical by default, that feels deliberate rather than generated.

---

## Core Features

**Image-to-Animation**
Upload any photo and output a smooth, looping short clip. The platform handles scene analysis automatically, or you can guide it manually using region selection.

**Region Selection**
Click and drag a bounding box over the part of the image you want to animate. A smart detection layer highlights the subject and opens a prompt panel so you can describe the motion in your own words.

**Prompt Guidance**
A built-in grammar and intent layer cleans up your prompt before it reaches the animation model, reducing misinterpretation and hallucinations without requiring you to learn prompt engineering.

**Speed Control**
A manual drag bar lets you set the pace of the animation after generation.

**Color Adjustment**
Change the color of selected objects after generation using a simple color picker and drag bar.

**Download**
Export your output as a clean MP4, ready to set as a live wallpaper or post directly.

---

## Who It Is For

ViziLive.ai is built for everyone. The creator making aesthetic content. The person who wants a living wallpaper from a photo they took on vacation. The designer who needs a subtle motion loop for a mood board. The student experimenting with AI for the first time. The platform does not assume technical knowledge, and it does not charge for access.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI |
| Database | Supabase |
| Frontend | HTML, CSS, JavaScript, Node.js |
| AI (animation) | Image-to-video model (TBD, Runway Gen-3 leading candidate) |
| AI (prompting) | Text-to-text grammar correction |

### Project Structure

```
ViziLive.ai/
│
├── backend/
│   ├── main.py                   FastAPI app entry point, route definitions, CORS
│   ├── ai_service.py             Image-to-video API wrapper (Runway Gen-3 or equivalent)
│   ├── prompt_service.py         Text-to-text grammar fix before prompts hit the AI model
│   ├── upload_handler.py         Multipart image intake, temp storage, image ID generation
│   ├── download_handler.py       Serves finished animation files to the frontend
│   └── requirements.txt
│
├── frontend/
│   ├── index.html                Main UI layout
│   ├── style.css                 Dark aesthetic styling
│   ├── app.js                    Core flow: upload → animate → download via fetch()
│   └── canvas_selector.js        Bounding box region selection tool on the canvas overlay
│
├── assets/
│   └── test_images/              Sample photos for smoke testing (nature, portrait, abstract)
│
├── .env                          API keys (AI model, Supabase)
├── .gitignore
└── README.md
```

`prompt_service.py` is kept separate from `ai_service.py` so the grammar correction call can be swapped or toggled independently of the animation model. `canvas_selector.js` is split from `app.js` to keep bounding box logic isolated and easy to upgrade when smarter region detection is added in a later phase.

---

## Project Status

Currently in early prototype phase. The core loop (upload, select, animate, download) is the build target. Auth, profiles, and extended features are scoped for future releases.

---

## Roadmap

**Prototype**
End-to-end flow for image upload, region selection, animation generation, and download. No account required.

**V1**
User profiles, saved gallery, multiple clip lengths (3, 5, 7, 10 seconds), horizontal and vertical output orientations.

**Long Term**
Text-to-image, image-to-image, text-to-video, full mobile UI, and expanded model capabilities.

---

*ViziLive.ai is free. It will stay free.*
