Real-Time Attendance Tracking System

📌 Project Overview
This project is a Real-Time Attendance Tracking System that uses facial recognition to automatically mark staff attendance. Instead of relying on manual registers or RFID cards, the system leverages AI and computer vision for accurate, secure, and automated attendance management.

🚀 Features

👤 Face Registration – Capture staff images via webcam and store with details.
📷 Real-Time Tracking – Continuous face monitoring at entry/exit points.
🤖 Facial Recognition – Uses DeepFace with OpenCV for live identification.
🗂 Attendance Logging – Logs in/out time into CSV and XAMPP database.
🌐 Frontend Integration – React-based interface for staff and admin.
⚡ Automation – Eliminates manual errors and prevents proxy attendance.

🛠 Tech Stack

Python – Core development
OpenCV – Real-time image capture
DeepFace – Facial recognition model
Django – Backend logic and staff management
React.js – Frontend interface
CSV / XAMPP (MySQL) – Attendance data storage

🔄 Workflow

Staff face is registered and linked with details.
Webcam captures live face at entry/exit.
DeepFace matches against the stored dataset.
If matched, system logs attendance in CSV & database.
Admin can view and manage records via the React frontend.

🎯 Impact

✅ Automates attendance marking
✅ Prevents proxy attendance
✅ Improves accuracy and efficiency
✅ Scalable to dashboards, IoT, or cloud
