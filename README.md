🦖 Air-Dino: Gesture-Controlled Chrome DinoA computer vision-based recreation of the classic Chrome Dinosaur game. Instead of using a spacebar, this version uses Real-Time Hand Tracking to trigger jumps.🚀 How It WorksThe project uses MediaPipe to detect 21 hand landmarks.The Trigger: The Euclidean distance between the Thumb tip (Landmark 4) and the Index finger tip (Landmark 8) is calculated every frame.The Action: When the distance exceeds a set threshold (e.g., when you open your hand), the Dino jumps.The Physics: Built with a custom gravity constant ($g = 1.8$) and velocity-based jumping to mimic the original game's "feel."🛠️ Built WithPython 3.10+OpenCV: For video processing and UI rendering.MediaPipe: For high-fidelity hand landmark detection.NumPy: For mathematical distance calculations.📦 Installation & SetupTo run this project locally, follow these steps:Clone the repository:Bashgit clone https://github.com/Jemelimercy/Dino-game_mediapipe.git
cd Dino-game_mediapipe
Set up a virtual environment (Recommended):Bashpython -m venv venv
# Activate on Windows:
.\venv\Scripts\activate
Install Dependencies:Bashpip install opencv-python mediapipe numpy
Add Assets:Ensure you have dino.png and cactus.png in the root folder.Run the Game:Bashpython main.py
🎮 ControlsOpen Hand (Pinch out): Jump'R' Key: Restart Game after crash'Q' Key: Quit Game
