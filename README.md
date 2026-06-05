# 🎵 Interactive 3D Music Visualizer

A premium, highly-responsive web-based 3D Music Visualizer designed to bring your favorite audio tracks to life. Built using **Three.js**, the **Web Audio API**, and **GSAP**, this application generates beautiful real-time 3D visualizations, custom particle effects, and glowing post-processing animations based on real-time audio frequency analysis.

---

## 🚀 Live Demo & Launching Locally

The visualizer is completely client-side and requires no complex installation. 

### Quick Start
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/kumarswamyg2005/3D-Music-Visualizer-.git
   cd 3D-Music-Visualizer-
   ```
2. **Open in Browser**:
   Simply double-click the `index.html` file to open it in your web browser. 

3. **(Recommended) Serve via Local Server**:
   To ensure smooth loading and prevent any browser security restrictions, run a simple local web server:
   - Using **Node.js**:
     ```bash
     npx serve .
     ```
   - Using **Python**:
     ```bash
     python -m http.server 8000
     ```
   Then navigate to `http://localhost:8000` (or the port specified).

---

## ✨ Features

- 🔮 **Reactive 3D Geometries**: Morph, distort, and animate 6 custom 3D shapes in real-time:
  - **Sphere (Icosahedron)**
  - **Cube**
  - **Torus**
  - **Octahedron**
  - **Dodecahedron**
  - **TorusKnot**
- 🎨 **Immersive Themes**: Toggle between 5 custom visual experiences on the fly:
  - 🌌 **Void**: Pure black minimalist space with glowing green highlights.
  - 🛰️ **Space**: Cosmic dark blue with deep purple grids and ambient starlight.
  - 👾 **Cyber**: A vibrant neon cyberpunk space with glowing hot pink grids.
  - 🟢 **Matrix**: digital rain-inspired dark green terminal space.
  - ❄️ **Aurora**: Oceanic teal and deep blue auroral lights.
- 🔊 **Advanced Audio Processing**:
  - **Radial Frequency Bars**: 128 dynamic bars surrounding the shape, mapping high/mid/low frequencies.
  - **Oscilloscope Wave Rings**: Custom sine-wave rings representing the physical audio waveform.
  - **Beat Detection**: Camera FOV pulses and shakes matching the bass intensity.
  - **Particle Burst Engine**: Emits 500+ colorful floating particles from the center coordinate on heavy beats.
  - **Custom Shaders**: Vertex distortion shader dynamically displaces the mesh surface based on mid/high-frequency energy, paired with a custom Fresnel glow fragment shader.
- 🎛️ **Premium User Interface**:
  - Drag-and-drop support for any `.mp3` or audio file.
  - Controls to adjust volume, pause/play, or change tracks anytime.
  - Interactive **Orbit Controls** allowing you to pan, zoom, and rotate the 3D scene.

---

## 🛠️ Technology Stack

- **Three.js (r128)**: Core 3D engine.
- **Three.js Post-Processing**: `EffectComposer`, `RenderPass`, and `UnrealBloomPass` for premium neon glows.
- **GSAP (GreenSock)**: Smooth UI transitions, theme fade-outs, and geometric scale animations.
- **HTML5 Web Audio API**: Decodes audio buffers, extracts real-time frequency data (`AnalyserNode`), and controls volume (`GainNode`).
- **GLSL Shaders**: Custom vertex and fragment shaders for real-time vertex displacement and glow/fresnel styling.

---

## 📖 How to Use

1. **Drop your track**: Drag and drop any `.mp3` file onto the window, or click anywhere on the landing screen to select an audio file from your device.
2. **Interact**: Use your mouse to rotate the scene, zoom in/out with the scroll wheel, or pan with right-click.
3. **Customize**: 
   - **Themes**: Click **V**, **S**, **C**, **M**, or **A** on the top right panel to change the atmosphere.
   - **Shapes**: Click **SP**, **CU**, **TO**, **OC**, **DO**, or **TK** to morph the center visualizer.
4. **Playback**: Use the play/pause button at the bottom, drag the volume slider, or click **NEW TRACK** to return to the upload screen.
