# AI Number Plate Detection & Automated Toll Management System

A real-time Automatic Number Plate Recognition (ANPR) web application built with **Python**, **Flask**, **OpenCV**, **EasyOCR**, and **MySQL**. The system captures live video frames, detects vehicle license plates using computer vision and OCR, verifies vehicle registration in a MySQL database, and automatically deducts toll charges from the owner's account balance.

---

## Features
- **Live Camera Plate Detection:** Captures frames from a webcam, crops the aligned license plate region, applies grayscale and bilateral filtering, and extracts plate numbers using EasyOCR.
- **Automated Toll Deduction:** Verifies detected vehicles against the MySQL database, deducts ₹50 per pass if sufficient balance is available, and logs every transaction with timestamps.
- **Vehicle & Balance Management:** Built-in web dashboard to register new vehicles, recharge account balances, view all registered vehicles, and delete records.
- **Duplicate Scan Cooldown:** Prevents accidental double-deductions for the same vehicle within a 10-second window.

---

## Tech Stack
- **Backend:** Python, Flask
- **Computer Vision & OCR:** OpenCV (`cv2`), NumPy, EasyOCR
- **Database:** MySQL (`mysql-connector-python`)
- **Frontend:** HTML5, CSS3, JavaScript (Fetch API, WebRTC Camera)

---

## Project Structure
AI-Number-Plate-Detection/
├── app.py               # Flask backend, OCR pipeline, and MySQL API routes
├── requirements.txt     # Python dependencies
├── static/
│   └── favicon.ico      # Web application icon
└── templates/
    └── index.html       # Frontend UI for live scanning & vehicle management




