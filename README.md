**Language:** [English](README.md) | [Español](README.es.md)

# Vehicle Detector and Counter (OpenCV) 🚗🛣️

![OpenCV + Python](https://img.shields.io/badge/OpenCV-Python%203.13-blue?logo=opencv)

This project is a computer vision system that detects and counts vehicles travelling along a highway, keeping a separate count per lane. It was developed for the **Fundamentos de Sistemas Inteligentes (FSI)** course in the Data Science and Engineering degree at **ULPGC**.

## 📝 Description
The program processes a video stream and uses digital image processing techniques to identify motion, track the vehicles and record how many cross the specific detection lines configured for three different lanes.

## 🚀 Live Demo
Watch the system in action detecting and counting vehicles in real time:

![Vehicle Counter Demo](App/demoapp.gif)

## ✨ Features
* **Motion Detection:** Uses the `MOG2` background subtractor to isolate moving objects.
* **Morphological Processing:** Filter application to remove noise and improve contour accuracy.
* **Counting Logic:** Based on tracking the vehicle centroid to avoid double counting.
* **Multi-lane:** Independent configuration for 3 lanes with real-time data display.

## 🛠️ Technologies Used
* **Python 3.x**
* **OpenCV:** For video processing and computer vision.
* **NumPy:** For efficient matrix handling and euclidean distance calculations.

## 📂 Repository Structure
```text
.
├── App/
│   ├── app.py           # Main script of the program
│   └── trafico01.mp4    # Sample video for processing
└── README.md            # Project documentation

```
## ⚙️ How It Works
1. **Background subtraction:** A binary mask of the moving objects is generated.
2. **Contour Detection:** The "blobs" that exceed a minimum defined area to be considered vehicles are identified.
3. **Car Class:** Each detection is instantiated as an object with position and centre properties.
4. **Cross Validation:** If the vehicle centre enters the coordinate range of a lane line, the corresponding counter is incremented.

## 🔧 Installation and Usage
1. **Clone the repository:**
   ```bash
   git clone https://github.com/aythamilorenzo/detector-contador-de-vehiculos.git
   ```

2. **Install the required dependencies:**
   ```bash
   pip install opencv-python numpy
   ```

3. **Run the application:**
   ```bash
   python App/app.py
   ```