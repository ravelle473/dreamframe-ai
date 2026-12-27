DREAMFRAME AI — COMPLETE CREATIVE WORKSPACE (V1)

Included and working:
- Responsive mobile/laptop web app UI
- AI Studio prompt builder for video, image, story and shot design
- Character Memory library, saved locally
- Storyboard / trailer scene planner with duration total
- JSON storyboard export
- Voice-over and sound-design brief builder
- Local project saving, deletion and prompt copy
- PWA manifest and basic offline caching shell

Not yet connected:
- Actual text-to-video / image-to-video rendering
- Image generation, voice synthesis, music generation
- MP4 rendering and timeline video editing
- User accounts and cloud sync

Why: those require model inference services, GPU resources, or API credentials. This package does not claim to generate media without a model. A completely free, unlimited cloud video model is not a realistic guarantee.

Run on a laptop:
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000

On Android:
- Host this folder on an HTTPS static host, then open it in Chrome.
- Use Chrome menu > Install app / Add to Home screen.
- Browser local storage is device-specific; data does not automatically sync between phone and laptop.

Next engineering phase:
Connect a real generation backend (e.g. a locally hosted open-source model workflow) and test it on the user's hardware before enabling generation buttons.
