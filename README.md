# Air Keyboard ⌨️💨

An interactive computer vision application that allows users to type on a virtual "air keyboard" using hand gestures captured by a webcam. Powered by OpenCV and MediaPipe, this project tracks hand landmarks in real time to detect key presses and streamline hands-free text input.

---

## 🌟 Key Features

- **Real-Time Hand Tracking:** Utilizes MediaPipe's robust hand tracking model to detect fingers and landmarks effortlessly.
- **Virtual On-Screen Keyboard:** Overlay keyboard layout displayed directly on the live camera feed.
- **Gesture-Based Typing:** Simple pinch, tap, or distance-threshold gestures to trigger key presses.
- **Dynamic Text Input Display:** A live text box displaying typed characters, backspaces, and spacebar actions in real time.
- **Multi-Platform Support:** Compatible with Windows, macOS, and Linux.

---

## 🛠️ Tech Stack

- **Python 3.8+**
- **OpenCV (`opencv-python`):** For real-time video processing and visual UI overlay.
- **MediaPipe:** For high-accuracy hand and finger landmark tracking.
- **PyAutoGUI** *(Optional)*: For forwarding typed keys to OS-level system inputs.
- **NumPy:** For math operations and distance calculations.

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed on your system. You can verify your version by running:

```bash
python --version
```

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/air-keyboard.git
   cd air-keyboard
   ```

2. **Create a Virtual Environment (Recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install Required Packages**
   ```bash
   pip install opencv-python mediapipe numpy pyautogui
   ```

---

## 💻 Usage

Run the main application script:

```bash
python main.py
```

### How to Operate:
1. Ensure your webcam is connected and well-lit.
2. Hover your **Index Finger** over any key on the on-screen keyboard.
3. Bring your **Index Finger** and **Thumb** together (pinch gesture) or bring your finger closer to the camera to register a key press.
4. Use the designated **Space** and **Delete** keys to manage spaces and erase characters.
5. Press `q` or `ESC` on your hardware keyboard to close the application.

---

## 📁 Project Structure

```text
air-keyboard/
│
├── main.py              # Main application loop and gesture detection
├── keyboard_layout.py   # Keyboard UI construction and key layout definitions
├── hand_tracker.py      # MediaPipe hand tracking utility wrapper
├── requirements.txt     # List of dependencies
└── README.md            # Project documentation
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request if you'd like to add new features, support standard layouts (AZERTY, DVORAK), or improve gesture detection logic.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.