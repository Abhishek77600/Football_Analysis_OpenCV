
# ⚽ Football Analysis using Computer Vision & Machine Learning

## 📌 Overview
This project is an **end-to-end Football Match Analysis System** built using **Computer Vision and Machine Learning techniques**.  
It automatically detects and tracks **players, referees, and the football** from match videos and generates meaningful analytics such as **team-wise ball possession, player speed, and distance covered**.

The project integrates **YOLO**, **K-Means clustering**, **Optical Flow**, and **Perspective Transformation** to solve real-world sports analytics challenges.

---

## 🎯 Objectives
- Detect and track players, referees, and the football in match videos
- Assign players to teams based on jersey color
- Calculate team-wise ball possession percentage
- Compensate for camera movement
- Convert pixel movement into real-world distance (meters)
- Compute player speed and total distance covered

---

## 🚀 Features
- ✅ Real-time object detection using YOLO  
- ✅ Multi-object tracking across frames  
- ✅ Team classification using K-Means color clustering  
- ✅ Ball possession analysis  
- ✅ Camera motion estimation using Optical Flow  
- ✅ Perspective transformation for accurate distance measurement  
- ✅ Player speed and movement analytics  

---

## 🧠 Technologies Used

### 🔍 Computer Vision & ML
- YOLO (Object Detection)
- K-Means Clustering (Team Classification)
- Optical Flow (Camera Motion Estimation)
- Perspective Transformation

### 🛠 Programming & Libraries
- Python
- OpenCV
- NumPy
- Scikit-learn
- Matplotlib

---

## 📂 Project Structure
```
football_analysis/
│
├── input_videos/        # Input football match videos
├── output_videos/       # Output videos with annotations
├── models/              # YOLO models and weights
├── utils/               # Utility functions (tracking, transformations)
├── main.py              # Main execution file
├── requirements.txt     # Required dependencies
└── README.md            # Project documentation
```

---

## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/your-username/football-analysis.git
cd football-analysis
```

2. **Create a virtual environment (optional but recommended)**
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

1. Place your football match video inside the `input_videos/` folder  
2. Run the main script:
```bash
python main.py
```
3. The processed video and analytics will be saved in `output_videos/`

---

## 📊 Output
- Annotated video with detected players, referees, and football
- Team-wise ball possession percentage
- Player-wise speed and distance covered
- Motion-compensated tracking results

---

## 🧪 Use Cases
- Football match performance analysis
- Player fitness and movement tracking
- Sports analytics research projects
- Computer Vision & ML learning projects

---

## 📌 Future Enhancements
- Live match analysis support
- Heatmap generation for player movement
- Pass detection and shot analysis
- Player re-identification across camera views
- Deep learning-based team classification

---

## 🤝 Contribution
Contributions are welcome!  
Feel free to fork the repository, create a branch, and submit a pull request.

---

## 📜 License
This project is licensed under the **MIT License**.

---

## 👤 Author
**Abhishek Acharya**  
Data Science & Machine Learning Enthusiast  

If you like this project, don’t forget to ⭐ the repository!
