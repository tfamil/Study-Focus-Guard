# Parama Padida 📵

A browser-based focus guard that uses your webcam and an on-device object-detection model to notice when a **cell phone stays visible** and interrupt the distraction with a local Tamil comedy clip.

The project is intentionally small: one HTML file, one MP4, no backend, no database, and no video recording code.

> The current code detects the COCO-SSD class `cell phone`. It does not understand whether you are actually scrolling, whether you picked the phone up, or whether the phone is being used productively.

## What it does

- Loads TensorFlow.js and COCO-SSD in the browser.
- Requests **video-only** webcam permission (`audio: false`).
- Runs object detection against the live webcam element.
- Looks specifically for a `cell phone` prediction with confidence of at least **0.55**.
- Builds up a phone-detection counter while a phone is visible.
- Triggers after the configured threshold is reached; the default is **20**.
- Pauses detection while the interruption is on screen.
- Plays the bundled `nag-video.mp4` interruption clip.
- Lets you dismiss the interruption manually, or dismisses it when the clip ends.
- Waits **15 seconds** after an interruption before re-arming detection.
- Lets you pause and resume detection from the page.

## Important behavior from the current code

### It is not recording your webcam

There is no `MediaRecorder`, recording buffer, upload endpoint, backend, or frame-storage logic in the supplied code. Webcam frames are passed to the in-page object detector.

The webcam request is explicitly:

```javascript
navigator.mediaDevices.getUserMedia({ video: true, audio: false })
```

So microphone audio is not requested.

### It still needs the internet to load its ML dependencies

The page loads these pinned browser libraries from jsDelivr:

```text
@tensorflow/tfjs 4.20.0
@tensorflow-models/coco-ssd 2.2.3
```

`cocoSsd.load()` also needs to obtain the model assets before detection can begin. Inference then runs in the browser, but the project is not fully offline in its current form.

### Pause does not turn the camera off

The **Pause** button toggles the detection loop. It does not stop the webcam `MediaStream`, so the browser camera remains open after the guard has been started.

Closing the tab stops the page entirely. If you want Pause to release the camera too, the code would need to call `stop()` on the stream's video tracks.

### The threshold is not literally "consecutive frames"

The UI currently says "consecutive detection frames", but the implementation uses a decaying counter:

```javascript
if (phoneSeen) {
  consecutiveHits++;
} else {
  consecutiveHits = Math.max(0, consecutiveHits - 1);
}
```

That means intermittent detections can still accumulate over time. A missed frame subtracts one rather than resetting the counter to zero.

## Project structure

```text
parama-padida/
├── focus-guard.html
└── nag-video.mp4
```

The bundled interruption file is a **7-second, 1024×576 H.264 MP4 with AAC audio**. It is not a GIF.

## Run it locally

A local web server is the most reliable way to use browser webcam APIs.

From the project directory, run:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/focus-guard.html
```

Allow camera access when your browser asks for permission.

The model must finish loading before **Start Guarding** becomes available.

## How detection works

The core decision is:

```javascript
const phoneSeen = predictions.some(
  (p) => p.class === 'cell phone' && p.score >= 0.55
);
```

When `phoneSeen` is true, the counter increases. When it is false, the counter decreases by one. Once the counter reaches the slider threshold, the page:

1. stops the detection loop;
2. shows a full-screen black interruption overlay;
3. rewinds `nag-video.mp4` to the beginning;
4. plays the clip;
5. resumes guarding after dismissal plus a 15-second cooldown.

## Sensitivity

The slider supports values from **5 to 60** and defaults to **20**.

Lower values interrupt faster but may be more sensitive to false positives. Higher values require the detector to keep seeing the phone for longer.

The UI estimates time by dividing the threshold by 10, but the actual detection rate depends on your browser, hardware, webcam, and model inference speed. The displayed seconds are therefore only a rough estimate.

## Customize it

### Detection confidence

Change:

```javascript
const CONFIDENCE_MIN = 0.55;
```

Increase it to demand more confident phone detections. Decrease it to make detection more permissive.

### Cooldown

Change:

```javascript
const COOLDOWN_MS = 15000;
```

### Default trigger threshold

Change the slider's `value`:

```html
<input type="range" id="frameThreshold" min="5" max="60" value="20" />
```

### Interruption clip

Replace `nag-video.mp4` with another compatible video while keeping the same filename, or update this line:

```html
<video id="nagVideo" src="nag-video.mp4" playsinline></video>
```

### Caption

Edit:

```html
<div class="caption">Phone spotted. Put it down and get back to it. 📵</div>
```

## Privacy model

Based on the supplied source code:

- webcam audio is disabled;
- there is no video-recording API usage;
- there is no application backend;
- there is no code that uploads webcam frames;
- detection is performed from the webcam element in the browser.

However, the page does make external network requests to load TensorFlow.js, COCO-SSD, and the model assets. Those requests are separate from the webcam frames themselves.

If you want a genuinely offline build, vendor the JavaScript libraries and model assets locally instead of loading them from remote sources.

## Known limitations and edge cases

- COCO-SSD can produce false positives and false negatives.
- A phone sitting visibly on a desk can trigger the guard even if you are not using it.
- The code does not detect "phone pickup" as an action; it detects a visible phone object.
- Camera permission errors are not currently caught, so denying permission can leave the UI stuck after clicking Start.
- Model-loading failures are not currently caught either.
- Browser autoplay policy may prevent the MP4's audio from starting automatically in some environments.
- Repeated rapid Pause/Resume actions can potentially create overlapping asynchronous detection loops.
- Pause leaves the webcam stream running.
- The UI says "consecutive" detections even though the code uses a decaying counter.
- The CSS for the subtitle currently contains `margin-top: 0 0 16px`, which is not a valid `margin-top` value; it was likely intended to be `margin: 0 0 16px`.

## Suggested next improvements

- Add `try/catch` handling around model loading and webcam permission.
- Add a real **Stop Camera** action.
- Decide whether the trigger should use true consecutive frames or keep the current decay behavior and rename the UI accordingly.
- Show the detected confidence and counter for easier calibration.
- Prevent duplicate detection loops with a single loop token or cancellation mechanism.
- Vendor the ML dependencies if offline/privacy-hardening is a goal.
- Add a simple favicon/title/branding pass so the page name matches **Parama Padida** instead of the current `Study Focus Guard` title.

## Media and licensing note

The supplied repository includes a Tamil movie/comedy video clip and no license file. Before making the repository public, make sure you have permission to redistribute that clip. If not, keep the media out of the public repository and let users provide their own clip, or replace it with media you created or have redistribution rights for.

The source code also has no explicit software license in the supplied project. Add one only after deciding how you want others to be allowed to use your code.
