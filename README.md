# Subtitle Studio

A free-first, mobile-friendly bilingual subtitle editor. Select a local video, transcribe speech with Whisper in the browser, translate segments to Persian, edit captions, export SRT, and burn captions into an MP4.

## Run locally

`npm install`
`npm run dev`

## Notes

The first run downloads model/runtime assets and may use substantial memory. Browser support and phone performance vary. Automatic speech recognition can be inaccurate for songs; review text before exporting. Translation currently uses the public MyMemory endpoint and depends on availability and usage limits. This is an experimental web app, not an Android APK yet.


Latest deployment note: improved Whisper model selection, subtitle timestamp normalization, and Turkish-to-Persian translation language mapping.

UI fix: original subtitle textarea uses source-language direction and transcript segments are sorted by start time.
