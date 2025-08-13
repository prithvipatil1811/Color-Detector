# Color-Detector
Color Detector using Python
🎨 Color Detector
A real-time color detection tool using OpenCV, Pandas, and SciPy.
Double-click anywhere in the live camera feed to identify the nearest color name and its RGB values.

📌 Features
Detects colors from live webcam feed in real-time.

Uses a color dataset (colors.csv) for accurate name matching.

Displays both the color name and RGB values upon selection.

Automatically adjusts text color for visibility based on background brightness.

🖥️ Demo
Run the script.

A live webcam window will open.

Double-click anywhere in the video feed to detect the color.

Press Esc to exit.

Install Dependencies
Make sure you have Python 3 installed. Then install the required packages:
pip install opencv-python pandas numpy scipy

Run the script:
python color_detector.py

Controls:

Double Left Click → Detect color at that point.

Esc → Quit application.

⚙️ How It Works
Loads colors.csv into a Pandas DataFrame.

Builds a KDTree from RGB values for fast nearest-color search.

Captures video from the webcam.

On double-click, fetches RGB value from the selected pixel.

Finds the nearest color name from the dataset.

Displays a colored rectangle with the name and RGB values.

👨‍💻 Author
Prithviraj Patil
GitHub: @prithvipatil1811
