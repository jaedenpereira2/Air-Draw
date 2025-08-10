# AirDraw — Draw in the Air with Hand Gestures

**AirDraw** is a browser-based interactive tool that lets you draw in the air using your webcam and hand gestures.  
By tracking your hand in real time, it detects when you pinch your thumb and index finger together and translates that into brush strokes on a virtual canvas.

---

## ✨ Features

- **Hand Gesture Drawing** — Pinch your thumb and index finger to start drawing.
- **Real-Time Tracking** — Powered by [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) for smooth, accurate gesture detection.
- **Custom Brush Settings** — Change color, brush size, and smoothness.
- **Canvas Controls** — Clear your drawing, save as PNG, toggle mirror mode, or start/stop the camera.
- **FPS Counter** — Shows real-time performance.
- **Web-based** — No installation required; works in supported desktop browsers.

---

## 🛠️ Technologies Used

- **HTML5** — Structure of the application.
- **CSS3** — Modern styling, gradients, and responsive layout.
- **JavaScript (ES6)** — Application logic, event handling, and canvas drawing.
- **[MediaPipe Hands](https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js)** — Machine learning model for detecting hand landmarks.
- **[MediaPipe Camera Utils](https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js)** — Simplified camera access and frame management.
- **HTML5 Canvas API** — Rendering both the video feed and the drawing strokes.

---

## ⚙️ How It Works

1. **Camera Access**  
   - The app requests access to your webcam using MediaPipe's `Camera` utility.
   - Live video is displayed in the background.

2. **Hand Landmark Detection**  
   - MediaPipe Hands processes each video frame to detect 21 hand landmarks.
   - The script focuses on:
     - **Index Finger Tip** → `landmarks[8]`
     - **Thumb Tip** → `landmarks[4]`

3. **Pinch Detection**  
   - The Euclidean distance between the thumb tip and index tip is calculated.
   - If the distance is below a threshold (adjusted based on resolution), the app considers it a **pinch** → drawing mode.

4. **Drawing on Canvas**  
   - While in pinch mode, smoothed coordinates are drawn on the second canvas (`draw`).
   - Smoothing is applied via linear interpolation (`lerp`) for stability.

5. **Controls**  
   - Color Picker → Changes stroke color.
   - Brush Size Slider → Adjusts line thickness.
   - Smoothness Slider → Adjusts motion smoothing.
   - Clear Button → Clears all drawings.
   - Save Button → Saves merged video snapshot + drawing as PNG.
   - Mirror Toggle → Flips the video feed horizontally.
   - Camera Toggle → Starts or stops camera feed.

---

## 🚀 How to Use

1. **Open in a Desktop Browser**  
   (Google Chrome recommended for best performance.)

2. **Allow Camera Access**  
   - When prompted, grant permission for webcam usage.

3. **Start Drawing**  
   - Hold your hand in view.
   - Pinch thumb and index finger together to start drawing.
   - Move your hand to draw lines on the screen.

4. **Customize Settings**  
   - Change brush color, size, or smoothness using the controls.
   - Toggle mirror mode if you want the video feed flipped.
   - Stop the camera when done.

5. **Save Your Drawing**  
   - Click **Save PNG** to download a snapshot of your artwork.

---

## 📌 Requirements

- A **desktop browser** (Chrome, Edge, Firefox).
- A **webcam** with good lighting for better tracking.
- Internet connection to load MediaPipe libraries from CDN.


---

## 📄 License

This project is open-source and free to use under the MIT License.
