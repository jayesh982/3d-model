❤️ Heart Anatomy Explorer — AR/VR 3D Model

An interactive, browser-based 3D/AR/VR heart anatomy explorer built with A-Frame and WebXR. It renders a beating, anatomically detailed heart model that users can rotate, inspect, and explore in mixed reality — complete with a live ECG monitor, disease simulations, and an AI-powered clinical intelligence HUD.

No app install required — it runs directly in the browser and supports VR headsets (e.g. Meta Quest) via WebXR.

✨ Features


Interactive 3D Heart Model — GLB-based beating heart (interior chambers) and a static exterior anatomical model, both auto-scaled to fit the scene.
AR/VR Support — Built on WebXR with optional features for local floor, bounded floor, and hand tracking; usable in desktop browsers, mobile AR, and VR headsets.
Blood Flow Journey — Animated visualization of blood particles flowing through the heart's chambers.
Live ECG Monitor — Real-time, canvas-drawn ECG waveform that changes shape based on heart rate and selected condition.
Disease Simulation — Switch between simulated cardiac conditions:

Healthy (no disease)
Myocardial Infarction (heart attack)
Cardiomyopathy
Ventricular Fibrillation
AV Heart Block



AI Cardiac Intelligence HUD (ml_integration.js) — A floating in-scene dashboard that runs simple rule-based inference on live vitals to display:

Real-time BPM, blood pressure, and rhythm
Risk analysis with confidence score
AI-assisted treatment recommendations
Treatment success-rate prognosis, visually bound to the heart model's color



Adjustable Heart Rate (BPM) — Live control that drives the heart animation speed, ECG waveform, and AI HUD simultaneously.
Part Inspection — Click/tap on anatomical structures (valves, chambers, etc.) to view descriptions and function info in an info panel.
Audio Feedback — Lub-dub heartbeat sound synced to the animation, with mute toggle.
Responsive UI — HUD and control panels adapt to screen size and VR viewport.


🛠️ Tech Stack


A-Frame 1.5.0 — WebXR/3D scene framework
aframe-extras 7.2.0 — animation mixer & controls
Vanilla JavaScript (custom A-Frame components)
HTML5 Canvas (ECG rendering)
glTF/GLB 3D models


📁 Project Structure

├── index.html            # Main application (full feature set — recommended entry point)
├── deployed.html          # Production/deployed build variant
├── temp.html               # Working/experimental build
├── ml_integration.js      # AI Cardiac Intelligence HUD (A-Frame component)
└── assets/
    ├── beating-heart-mr.glb                            # Interior/beating heart model
    └── human_heart_3d_model__anatomy__medical_project.glb  # Exterior anatomical model


Note: index.html, deployed.html, and temp.html are different build variants of the same app. index.html currently contains the most complete feature set. Consider consolidating to a single entry point before publishing.



🚀 Getting Started

Prerequisites


A modern browser (Chrome recommended for WebXR support)
Optional: WebXR API Emulator extension for testing VR without a headset
Optional: A WebXR-compatible VR headset (e.g. Meta Quest) for full immersive mode


Run Locally

Because the app loads 3D assets (.glb files) via relative paths, it must be served over HTTP — opening the HTML file directly (file://) will not work due to browser CORS restrictions.

bash# Clone the repository
git clone https://github.com/<your-username>/Heart-3d-model-ARVR.git
cd Heart-3d-model-ARVR

# Serve with any static server, for example:
python3 -m http.server 8080
# or
npx serve .

Then open http://localhost:8080 in your browser.

Enter VR Mode


Click the VR/AR button in the bottom corner of the scene.
On desktop, use the WebXR API Emulator to simulate a headset.
On a VR headset's browser, navigate to the hosted URL and enter immersive mode directly.


🎮 Usage


Rotate/Inspect: Click and drag (or use the on-screen controls) to rotate the heart.
Disease Selector: Choose a condition from the dropdown to see how the heart, ECG, and AI HUD respond.
BPM Slider: Adjust heart rate in real time.
Part Labels: Click on a heart structure to view its name and function.
Mute Button: Toggle heartbeat audio on/off.
Blood Flow Toggle: Turn the animated blood particle journey on/off.


🧠 AI HUD Logic

ml_integration.js registers an ai-hud A-Frame component that reads global state (window.targetBPM, window.currentDisease, window.isFibrillation) each frame and runs a rule-based inference to produce a risk level, confidence score, recommendation, and prognosis. This is a simulated/educational model, not a real diagnostic system — see Disclaimer below.

⚠️ Disclaimer

This project is intended for educational and demonstration purposes only. The "AI" diagnostic logic is simulated (rule-based) and is not a real medical or diagnostic tool. It should not be used for actual clinical decision-making, diagnosis, or treatment.

🗺️ Roadmap Ideas


Consolidate index.html / deployed.html / temp.html into a single maintained build
Replace rule-based HUD logic with a real ML model
Add more anatomical structures and disease states
Mobile AR (marker-based/markerless) support


📄 License

Add your preferred license here (e.g. MIT).

🙌 Acknowledgements
jayesh982


A-Frame by Supermedium
aframe-extras
3D heart models used under their respective licenses
