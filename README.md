🔐 Python Keylogger Simulation – Client & Server Lab

This project is a controlled lab simulation of a basic Python keylogger that captures keystrokes and mouse activity, stores them in a file, and then sends the log file to a Flask-based server.

⚠️ Disclaimer:
This project is created strictly for educational and research purposes to understand how keyloggers work and how data can be exfiltrated via client-server communication.
It must not be used for malicious activity. Misuse of such techniques is illegal and punishable by law.

📹 Demo Video

I have uploaded a detailed walkthrough video of this project on LinkedIn.
👉[Watch the LinkedIn Post & Demo](https://www.linkedin.com/posts/shreyas-r-59383b2a9_cybersecurity-ethicalhacking-pythonprojects-activity-7369804099338313728-KgaR)

📝 Project Overview

Client Side: Captures keystrokes & mouse clicks, logs them into a text file.

Server Side: A Flask server that receives the uploaded file via POST request and saves it locally.

Flow:

Keystrokes & mouse activity → log.txt.

Client sends log.txt → Flask server.

Server stores logs for analysis.

🚀 Key Learnings

Basics of keylogger mechanics.

Client-server file transfer using Flask.

Importance of ethical boundaries while experimenting with security concepts.

📌 Notes

The actual code is not uploaded here for safety reasons.

This repository serves as a documentation & showcase of the project.

Please use responsibly and only in controlled environments.

✨ Developed by Shreyas R | LinkedIn : https://www.linkedin.com/in/shreyas-r-59383b2a9/
