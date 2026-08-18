# Study-Focus-Guard
A tiny, single-page web app that uses your webcam to detect phone pickups while you study and interrupts your screen with a video clip until you put the phone down.  Everything runs entirely client-side in your own browser tab. There is no server, account, data upload, or browser extension required. Close the tab, and everything stops.
Why

Phone-scrolling mid-study-session is a habit loop, not a willpower failure. This is a lightweight, self-installed "catch yourself in the act" tool: it uses your webcam to notice when a phone-shaped object shows up in frame, and if it stays there for a couple of seconds, it takes over your screen with a short clip until you dismiss it or it ends.

How it works
Uses TensorFlow.js and the pretrained COCO-SSD object detection model, loaded from a CDN and run entirely in-browser.
Every frame from your webcam is analyzed locally for a cell phone detection above a confidence threshold.
If the phone is detected for N consecutive frames (adjustable slider, default ~20 frames / ~2s), a full-screen overlay appears and plays nag-video.mp4.
The overlay clears automatically when the video ends, or you can dismiss it manually.
A short cooldown period follows each interrupt before detection re-arms, so it doesn't immediately re-trigger.

No frame, image, or detection result ever leaves your machine — there are no network calls at runtime other than the one-time model download (cached by the browser afterward).

Setup
Clone or download this repo.
Make sure focus-guard.html and nag-video.mp4 are in the same folder (swap in your own clip if you like — just keep the filename, or update the src in focus-guard.html).
Open focus-guard.html directly in your browser (double-click it, or open focus-guard.html / drag into a browser window).
Click Start Guarding and allow webcam access when prompted.

That's it — no build step, no npm install, no server.

Usage notes
Sensitivity slider: controls how many consecutive detection frames are needed before it triggers. Lower = twitchier, higher = more forgiving.
Pause button: temporarily stops detection without closing the tab.
Cooldown: 15 seconds after each dismissed interrupt before it can trigger again, to avoid instant re-fires.
Works best with reasonable lighting and the phone clearly visible to the webcam; heavy occlusion or very low light will reduce detection accuracy.
Customizing
Swap the video: replace nag-video.mp4 with any clip of your own. Keep the same filename, or edit the src="nag-video.mp4" attribute in focus-guard.html.
Change the caption: edit the .caption text in focus-guard.html.
Adjust confidence threshold: tweak CONFIDENCE_MIN in the script section (default 0.55).
Adjust cooldown length: tweak COOLDOWN_MS (default 15000 ms).
Limitations
Detection quality depends on your webcam, lighting, and camera angle — it's a convenience nudge, not a guaranteed lock.
Runs only while the browser tab is open and focused on-screen; it doesn't monitor other apps or the whole system.
Uses a general-purpose object detector (COCO-SSD), not a purpose-built phone detector, so occasional false positives/negatives are normal — use the sensitivity slider to tune.
Privacy

This project is designed to be something you run on your own device, on yourself, with full visibility into what it's doing — not a monitoring tool for anyone else. The entire detection pipeline runs locally; there is no backend, no analytics, and no data collection anywhere in this codebase.

