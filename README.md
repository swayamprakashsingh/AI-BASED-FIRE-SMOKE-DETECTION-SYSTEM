🔥 AI-BASED-FIRE-SMOKE-DETECTION-SYSTEM
📌 Overview

Ai Based Fire & Smoke Detection System is an intelligent safety solution designed to detect fire and smoke in real-time using deep learning and computer vision. This system helps industries prevent major accidents by providing early warnings and alerts.

It leverages a Convolutional Neural Network (CNN) model integrated with live video streaming to identify potential fire hazards instantly.

---

-|| Key Features ||-

-  Real-time fire and smoke detection
-  Supports webcam and video input
-  Deep Learning-based CNN model
-  Instant alert system for hazard detection
-  Web-based monitoring using Flask
-  High detection accuracy with optimized performance

---

-|| System Architecture ||-

The system is composed of the following components:

1. Frame Capture Module – Captures live video frames from a camera
2. Preprocessing Module – Resizes and prepares frames for the model
3. CNN Model – Detects fire/smoke patterns
4. Alert Manager – Triggers alerts when fire is detected
5. Web Interface – Displays real-time output via Flask

---

-|| Technologies Used ||-

- Python
- OpenCV
- TensorFlow / Keras
- Flask
- NumPy

---

-|| Project Structure ||-

Fire_Hazard_Realtime_monitoring_for_Industries/
│
├── app.py                  # Flask application
├── detect_fire.py          # Real-time detection logic
├── train_model.py          # CNN model training
├── model/                  # Saved trained model
├── static/                 # CSS, JS, images
├── templates/              # HTML files
├── dataset/                # Training dataset
├── requirements.txt        # Dependencies
└── README.md               # Project documentation

---

-|| Installation & Setup ||-

1. Clone the repository

git clone AI-BASED-FIRE-SMOKE-DETECTION-SYSTEM.git
cd AI-BASED-FIRE-SMOKE-DETECTION-SYSTEM

2. Create virtual environment (recommended)

python -m venv venv
source venv/bin/activate   # For Linux/Mac
venv\Scripts\activate      # For Windows

3. Install dependencies

pip install -r requirements.txt

4. Run the application

python app.py

---

 -|| Usage ||-

1. Launch the Flask application
2. Open the web interface in your browser
3. Start the webcam/video feed
4. The system will detect fire in real-time
5. Alerts will be triggered if fire is detected

---

-|| Model Details ||-

- Model Type: Convolutional Neural Network (CNN)
- Framework: TensorFlow / Keras
- Input: Image frames from video stream
- Output: Fire / No Fire classification
- Accuracy: ~89% (based on dataset)

---

-|| Results ||-

- Real-time detection with minimal delay
- Accurate identification of fire and smoke patterns
- Suitable for industrial safety monitoring

---

-|| Limitations ||-

- Performance may decrease in low-light conditions
- Requires a good quality dataset for higher accuracy
- False positives may occur in fire-like environments

---

-|| Future Scope ||-

-  Mobile app integration
-  Cloud-based monitoring system
-  IoT-based alarm system
-  Improved model accuracy with larger datasets

---

 Screenshots




---

 Author

Swayam Prakash Singh 
BCA Final Year Student

---

 License

This project is licensed under the MIT License.

---
  -|| Acknowledgements ||-

- Open-source libraries and frameworks
- Research papers on fire detection using deep learning

---
