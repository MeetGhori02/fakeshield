# PS-02 | FakeShield: Real-Time Deepfake Detection for Live Video Calls

![Difficulty](https://img.shields.io/badge/Difficulty-Medium--High-orange?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-AI%20%7C%20Cybersecurity%20%7C%20Computer%20Vision-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📌 Background
Deepfake attacks during video calls (such as identity fraud in KYC verification, financial meetings, and online academic exams) pose a rapidly growing security and integrity threat. Existing detection solutions operate offline on recorded videos, leaving live video streams completely unprotected against real-time manipulation.

---

## 🎯 Problem Statement
Build a **real-time deepfake detection system** that integrates as a browser extension or a virtual camera driver. The system must analyze incoming video streams frame-by-frame and flag manipulated faces using real-time visual overlays and audio alerts.

---

## ⚡ Technical Constraints
- 🚀 **Processing Speed:** Must process at minimum **15 FPS** on a standard CPU (GPU acceleration optional).
- 🎯 **Accuracy Benchmark:** False positive rate must **not exceed 10%** on a clean video benchmark.
- 📹 **Platform Integration:** Must work seamlessly with at least one major video call platform (**Google Meet**, **Zoom**, or **Microsoft Teams**) via browser extension or virtual camera.
- 🪶 **Model Efficiency:** Model architecture must be lightweight and optimized for low latency.

---

## 📦 Expected Output
A fully functional **Browser Extension** or **System-Level Virtual Camera Interceptor** with:
- Visible real-time confidence overlay displaying the probability/likelihood of deepfake manipulation.
- Immediate visual alerts (e.g., bounding boxes, warning banners) and audio alerts when manipulation is detected.

---

## ⚖️ Judging Emphasis
- **Speed** (Latency & FPS performance on standard hardware)
- **Accuracy** (Low false positive rate & precision detection)
- **Usability** (Intuitive interface & overlay clarity)
- **Integration Quality** (Smooth operation with video calling platforms)

---

## 📁 Repository Structure
```
.
├── README.md             # Main repository documentation & Problem Statement
└── PS-02.md              # Problem Statement reference file
```
