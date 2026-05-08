# LEGITIMATE KEYSTROKE SURVEILLANCE FOR CYBERSECURITY COGNIZANCE

A cybersecurity awareness and monitoring system developed using Python and Flask.  
This project is designed for educational and cybersecurity cognizance purposes to monitor keystroke activities, capture screenshots, detect flagged words, and visualize user activity securely using encrypted storage.

---

## Features

- Secure keystroke logging
- Encrypted log storage
- Screenshot capturing
- Flagged word detection
- Login authentication system
- Role-based access
- Activity visualization graphs
- Secure image encryption/decryption
- Dashboard for monitoring
- Flask web interface

---

## Technologies Used

### Backend
- Python
- Flask

### Frontend
- HTML
- CSS
- JavaScript

### Libraries
- Flask
- Requests
- Cryptography
- PyAutoGUI
- Pynput
- Pillow
- Matplotlib
- OpenCV
- NumPy

---

## Project Structure

```plaintext
FINAL1/
│
├── backend/
│   ├── app.py
│   ├── encryption.py
│   ├── keystroke_logger.py
│   ├── screenshot.py
│   ├── visualization.py
│   └── ...
│
├── frontend/
│   ├── templates/
│   ├── static/
│
├── keylogger/
│   ├── logs/
│   ├── images/
│   ├── screenshots/
│   └── graphs/
│
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/nazeem25/LEGITIMATE-KEYSTROKE-SURVEILLANCE-FOR-CYBERSECURITY-COGNIZANCE.git
```

### Navigate to Project

```bash
cd LEGITIMATE-KEYSTROKE-SURVEILLANCE-FOR-CYBERSECURITY-COGNIZANCE
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Virtual Environment

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux/Mac

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install flask requests cryptography pillow matplotlib pynput pyautogui opencv-python numpy
```

---

## Run the Application

```bash
python app.py
```

Open browser:

```plaintext
http://127.0.0.1:5000
```

---

## Authentication

### Default Credentials

| Username | Password |
|----------|----------|
| admin | password |

### Secret Codes

| Role | Secret Code |
|------|-------------|
| Teacher | Teacher123 |
| Principal | Principal123 |

---

## Functionalities

### Keylogger
- Captures keyboard activity securely
- Stores logs in encrypted format

### Screenshot Monitoring
- Periodically captures screenshots
- Encrypts stored screenshots

### Flagged Word Detection
- Detects suspicious or predefined words
- Stores metadata for review

### Visualization
- Generates activity graphs from logs

### Dashboard
- Displays monitoring information
- Shows login logs and analytics

---

## Security Features

- AES-based encryption for logs and images
- Authentication and session handling
- Restricted dashboard access

---

## Educational Purpose Disclaimer

This project is developed strictly for:

- Educational purposes
- Cybersecurity awareness
- Research and monitoring demonstrations

Unauthorized monitoring or misuse of this software may violate privacy laws and ethical guidelines.

---

## Future Enhancements

- Email alerts
- Cloud database integration
- Real-time monitoring
- Advanced analytics dashboard
- Machine learning threat detection

---

## Author

### Mohammed Nazeem N

GitHub:
https://github.com/nazeem25

---

## License

This project is intended for academic and educational use only.
