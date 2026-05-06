# PrintGuard AI – Predicting Failures in Additive Manufacturing

Final project for the Building AI course

---

## Summary

PrintGuard AI predicts failures in 3D printing processes using multiple sensors and layer-by-layer image acquisition data. By detecting early warning signs, it helps stop faulty prints before they waste time, material, and energy.

---

## Background

Additive manufacturing (3D printing) is widely used in prototyping, research, and industry, but **print failures remain a major issue**.

Common problems include:

* warping and detachment from the print bed
* nozzle clogging or extrusion issues
* layer shifting and structural defects

These failures:

* waste material (plastic, resin, elastoemr, ceramic, metal)
* consume machine time (often hours)
* require constant human supervision

**How common is this problem?**
Failure rates can be significant, especially for complex geometries or poorly tuned parameters. Even experienced users rely on trial-and-error.

**Personal motivation**
With a background in advanced manufacturing, I am interested in making processes more efficient and intelligent. Reducing failure rates is one of the most impactful improvements in additive manufacturing.

**Why it matters**

* reduces waste → more sustainable manufacturing
* improves productivity
* enables more autonomous production systems

![Maximize Efficiency with Predictive Analysis](https://frigate.ai/wp-content/uploads/2024/10/Predictive-analytics.png)

![AI Anomaly Detection in Manufacturing](https://www.aknitech.in/blog/wp-content/uploads/2026/01/AI-anomaly-detection-in-manufacturing-1024x682.webp)

---

## How is it used?

PrintGuard AI runs alongside a 3D printer during the printing process.

### Workflow

1. **Data collection**

   * printer sensors (temperature, melt pool area, heat source parameters (heat input, energy input), scanning speed, layer printing time, layer height)
   * camera capturing each layer in high resolution

2. **Real-time analysis**

   * sensor data → time-series model
   * images → defect detection model

3. **Prediction**

   * AI outputs probability of failure (e.g. 0–100%)

4. **Action**

   * alert user
   * optionally pause or stop the print

---

### Users

* engineers and researchers
* manufacturing companies
* hobbyists (makers, FabLabs)

---

### Example use case

A user starts a 6-hour print. After 1 hour, the AI detects abnormal temperature fluctuation and visual deformation → predicts high failure risk → alerts user → print is stopped → saves 5 hours of useless printing, energy consumption, and expensive material.

---

## Data sources and AI methods

### Data sources

This project depends heavily on **data quality and availability**.

#### 1. Sensor data (structured, time-series)

* nozzle temperature
* melt pool temperature
* bed temperature
* print speed
* heat source parameters (heat input, energy input)
* material flow rate
* layer time
* layer height

#### 2. Image data (unstructured)

* layer-by-layer photos or video frames
* camera mounted on printer

#### 3. Labels

* successful print (0)
* failed print (1)

---

### Where to get data

* **Self-collected data (recommended)**

  * use a Raspberry Pi + camera
  * log printer data (OctoPrint API)
 
#### Simple Octoprint Example

```
import requests

API_KEY = "YOUR_API_KEY"
URL = "http://octopi.local/api/printer"

headers = {
    "X-Api-Key": API_KEY
}

response = requests.get(URL, headers=headers)
data = response.json()

print("Nozzle temp:", data["temperature"]["tool0"]["actual"])
print("Bed temp:", data["temperature"]["bed"]["actual"])
```

* **Open datasets**

  * NIST Additive Manufacturing Benchmark datasets
  * research datasets (defect detection in AM)

---

### AI techniques

This project combines multiple AI approaches:

#### 1. Supervised Learning (core)

* classification: failure vs success

#### 2. Time-series modeling

* LSTM (Recurrent Neural Network)
* or Transformer-based sequence models

👉 Why: printing is a *process over time*

#### 3. Computer Vision

* Convolutional Neural Networks (CNNs)

👉 Why: defects are often visible before failure

#### 4. Multimodal Learning (advanced)

* combine sensor + image data

---

### Model architecture (conceptual)

```
Sensor Data ───► LSTM ───┐
                         ├──► Fusion Layer ───► Output (failure probability)
Image Frames ─► CNN ─────┘
```

```
3D Printer
   │
   ├── Sensor Data ──► OctoPrint ──► Raspberry Pi ──► AI Model
   │
   └── Camera ───────► Raspberry Pi ──► CNN Model
                                   │
                                   ▼
                         Failure Prediction
```

---

### Simple prototype (baseline model)

This is a **very simple starting point** using tabular data.

```
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

# Example dataset: [temp, speed, layer_time]
X = np.array([
    [200, 60, 5],
    [210, 80, 6],
    [190, 50, 4],
    [220, 90, 7],
    [195, 55, 4.5]
])

# Labels: 0 = success, 1 = failure
y = np.array([0, 1, 0, 1, 0])

# Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Train model
model = RandomForestClassifier(n_estimators=100)
model.fit(X_train, y_train)

# Evaluate
y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred))

# Predict new case
new_sample = [[205, 70, 5]]
prediction = model.predict(new_sample)

print("Prediction (0=success, 1=failure):", prediction)
```

---

### Example dataset (concept)

| temp | speed | layer_time | failure |
| ---- | ----- | ---------- | ------- |
| 200  | 60    | 5.0        | 0       |
| 210  | 80    | 6.0        | 1       |
| 195  | 55    | 4.5        | 0       |

---

## Challenges

This project does not solve everything:

### Technical limitations

* collecting labeled failure data is difficult
* models may not generalize across printers/materials
* real-time inference requires optimization

### Practical limitations

* requires hardware setup (camera, sensors)
* integration with printers can be complex

### Ethical considerations

* automation may reduce human oversight
* false positives → unnecessary interruptions
* false negatives → undetected failures

---

## What next?

This project could evolve into a full industrial solution:

### Short-term improvements

* collect real-world dataset
* implement CNN for image classification
* build simple dashboard

### Mid-term

* real-time monitoring system
* deploy on edge device (Raspberry Pi / Jetson Nano)

### Long-term vision

* fully autonomous 3D printers
* self-optimizing manufacturing systems (reinforcement learning)
* integration with Industry 4.0 platforms

---

## Repository structure

```
printguard-ai/
│── README.md
│── data/
│── notebooks/
│── src/
│   ├── train.py
│   ├── model.py
│   ├── data_loader.py
│── demo/
│   └── demo.py
│── requirements.txt
```

---

## Acknowledgments

* NIST Additive Manufacturing Benchmark datasets
* Scikit-learn (open-source ML library)
* OpenCV for computer vision
* Inspiration from predictive maintenance systems in Industry 4.0
* frigate.ai
* aknitech.in

This project follows open-source principles. Any external code, datasets, or images used will respect their respective licenses and include proper attribution.

