# blink
AIM (Algorithm + Implementation + Output)

## AIM:
To create a web-based eye-care monitoring system that tracks blinks, alerts users for eye strain, and provides a symptom checker for common eye problems.

## ALGORITHM:

Setup the Webcam:

Access the user’s webcam using navigator.mediaDevices.getUserMedia.

Stream video to a <video> element on the page.

Face and Eye Detection:

Use MediaPipe FaceMesh to detect face landmarks.

Identify landmarks for upper and lower eyelids (left and right eyes).

Compute Eye Aspect Ratio (EAR):

Calculate the vertical distance between eyelids (EAR) to detect if eyes are open or closed.

Threshold EAR < 0.014 → Eyes Closed (Blink detected).

Blink Counting:

Count blinks when eyes transition from open → closed.

Update the blink count on the page.

Eye Alerts:

If no blink for 20 seconds → alert user to blink.

If no blink for 30 seconds → alert for eye dryness.

If no blink for 45 seconds → alert for possible redness/strain.

Symptom Checker:

User selects an eye symptom from a dropdown.

Display solution or advice using alert().

## IMPLEMENTATION:

The code you provided is already a full implementation. Key parts:

HTML: Structure for routine, symptom checker, blink tracker.

CSS: Styling for page elements.

JavaScript:

Webcam setup (setupCamera()).

FaceMesh detection and blink algorithm (onFace() + getEAR()).

Alerts for eye care.

Symptom checker logic (checkSymptom()).

Important Functions:

function getEAR(upper, lower) { 
  return Math.abs(upper.y - lower.y); 
}

function onFace(results) {
  // Detect eyes and calculate EAR
  // Blink counting
  // Status update (eyes open/closed)
  // Alerts for blinking, dryness, redness
}

OUTPUT / RESULT:

Webcam Blink Tracker:

Detects when the user blinks.

Displays blink count in real-time.

Changes status indicator color:

Green → Eyes open

Red → Eyes closed

Alerts:

Reminds user to blink if not blinking.

Warns about dryness after 30 seconds without blinking.

Warns about potential redness/strain after 45 seconds.

Symptom Checker:

User selects a symptom from the dropdown.

Displays appropriate advice via alert.

Example Screenshots / Result Description:

Initial Load: Status: Waiting for face (gray dot)

When Eyes Open: Status: Eyes Open (green dot)

When Blink Detected: Status: Eyes Closed (red dot) + Blink Count increments + Blink Alert

Symptom Alert: Selecting “Dryness / Burning” → alert message: "Dry Eyes: Blink 10× slowly, drink water, and use artificial tears if needed."

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BlinkCare - Eye Care Monitor</title>
<style>
body { font-family: Arial, sans-serif; margin:0; padding:0; background:#ffffff; color:#333; }
header { background:#4ba6ff; padding:20px; text-align:center; color:white; font-size:28px; font-weight:bold; }
section { padding:20px; }
h2 { color:#0974c9; }
.routine-box, .checker-box, .monitor-box { background:#f5fbff; padding:15px; border-radius:10px; margin-bottom:20px; border:1px solid #dbeeff; }
button { background:#0974c9; color:white; padding:10px 15px; border:none; border-radius:5px; cursor:pointer; }
button:hover { background:#065a9a; }
footer { background:#4ba6ff; color:white; padding:10px; text-align:center; }
select { padding:10px; border-radius:5px; border:1px solid #ccc; }
video { border:1px solid #ccc; border-radius:10px; width:320px; height:240px; }
.status-indicator { display:inline-block; width:15px; height:15px; border-radius:50%; margin-left:10px; }
.counter { font-weight:bold; font-size:18px; color:#0974c9; }
</style>
</head>
<body>

<header>BlinkCare – Protect Your Eyes</header>

<section>

<h2>Daily Eye-Care Routine</h2>
<div class="routine-box">
<p>Splash cool water on eyes (Morning)</p>
<p>Blink fast 10× every 20 minutes of screen time</p>
<p>Look 20 feet away for 20 seconds (20–20–20 rule)</p>
<p>Warm towel on eyes at night + light massage</p>
</div>

<h2>Symptom Checker</h2>
<div class="checker-box">
<label>Select a symptom:</label><br><br>
<select id="symptom">
<option value="dry">Dryness / Burning</option>
<option value="blurry">Blurry Vision</option>
<option value="headache">Headache From Screen</option>
<option value="red">Redness / Itching</option>
<option value="spots">Black spots / Flashes</option>
</select>
<br><br>
<button onclick="checkSymptom()">Show Solution</button>
</div>

<h2>Eye Monitor & Blink Tracker</h2>
<div class="monitor-box">
<video id="webcam" autoplay></video>
<p id="eye-status">Status: Waiting for face <span class="status-indicator" id="status-dot" style="background:gray;"></span></p>
<p class="counter">Blink Count: <span id="blinkCount">0</span></p>
</div>

</section>

<footer>© 2025 BlinkCare • Mini Project</footer>

<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh"></script>

<script>
function checkSymptom() {
let s = document.getElementById("symptom").value;
let msg = "";
if(s==="dry") msg="Dry Eyes: Blink 10× slowly, drink water, and use artificial tears if needed.";
else if(s==="blurry") msg="Blurry Vision: Practice 20–20–20 rule & reduce screen brightness. Visit optometrist if persists.";
else if(s==="headache") msg="Headache: Keep screen at eye level, take breaks every 30 mins, increase font size.";
else if(s==="red") msg="Redness: Rinse eyes with cool water, avoid rubbing, apply cold compress.";
else if(s==="spots") msg="⚠ Serious Warning: Sudden black spots or flashes require immediate doctor visit.";
alert(msg);
}

const video = document.getElementById("webcam");
const statusText = document.getElementById("eye-status");
const dot = document.getElementById("status-dot");
const blinkCountEl = document.getElementById("blinkCount");

let blinkCount = 0;
let eyesClosed = false;
let lastBlink = Date.now();
let drynessAlert = false;
let redAlert = false;

async function setupCamera() {
  const stream = await navigator.mediaDevices.getUserMedia({ video: true });
  video.srcObject = stream;
}
setupCamera();

function getEAR(upper, lower) { return Math.abs(upper.y - lower.y); }

function onFace(results) {
  if (!results.multiFaceLandmarks || results.multiFaceLandmarks.length === 0) {
    statusText.innerHTML = "Status: Waiting for face <span class='status-indicator' id='status-dot' style='background:gray;'></span>";
    dot.style.background = "gray";
    return;
  }

  const face = results.multiFaceLandmarks[0];
  const leftUpper = face[159], leftLower = face[145];
  const rightUpper = face[386], rightLower = face[374];

  const leftEAR = getEAR(leftUpper, leftLower);
  const rightEAR = getEAR(rightUpper, rightLower);
  const avgEAR = (leftEAR + rightEAR) / 2;

  if (avgEAR < 0.014) {
    if (!eyesClosed) {
      blinkCount++;
      blinkCountEl.innerText = blinkCount;
      alert("Blink Detected!");
      lastBlink = Date.now();
      drynessAlert = false;
      redAlert = false;
      eyesClosed = true;
    }
    dot.style.background = "red";
    statusText.innerHTML = "Status: Eyes Closed <span class='status-indicator' id='status-dot' style='background:red;'></span>";
  } else {
    eyesClosed = false;
    dot.style.background = "green";
    statusText.innerHTML = "Status: Eyes Open <span class='status-indicator' id='status-dot' style='background:green;'></span>";
  }

  let now = Date.now();

  if (now - lastBlink > 20000) {
    alert("⚠ Blink Now – you are not blinking!");
    lastBlink = now;
  }

  if (now - lastBlink > 30000 && !drynessAlert) {
    alert("⚠ Eyes becoming DRY — close eyes and relax!");
    drynessAlert = true;
  }

  if (now - lastBlink > 45000 && !redAlert) {
    alert("🟥 Eyes may be RED — Take rest!");
    redAlert = true;
  }
}

const faceMesh = new FaceMesh({ locateFile: f => `https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/${f}` });
faceMesh.setOptions({ maxNumFaces:1, refineLandmarks:true, minDetectionConfidence:0.5, minTrackingConfidence:0.5 });
faceMesh.onResults(onFace);

const camera = new Camera(video, {
  onFrame: async () => await faceMesh.send({ image: video }),
  width: 320, height: 240
});
camera.start();
</script>

</body>
</html>
```
## output
<img width="1904" height="956" alt="image" src="https://github.com/user-attachments/assets/b6a82aa7-1199-4b36-aca6-45b6711ee668" />

## RESULT
RESULT: BlinkCare – Eye Care Monitor

Webcam Blink Detection:

The system successfully accesses the webcam and detects the user’s face.

Eye blinks are tracked in real-time.

Blink count increments every time a blink is detected.

Status indicator changes color:

Green → Eyes Open

Red → Eyes Closed

Eye Alerts:

If the user does not blink for 20 seconds → Alert: ⚠ “Blink Now – you are not blinking!”

If the user does not blink for 30 seconds → Alert: ⚠ “Eyes becoming DRY — close eyes and relax!”

If the user does not blink for 45 seconds → Alert: 🟥 “Eyes may be RED — Take rest!

