# DermaAssist AI
### AI-Assisted Skin Health Monitoring and Follow-Up Prototype

**DermaAssist AI** is an independent biomedical engineering project that explores the integration of artificial intelligence, image processing, embedded systems, and digital health technologies for skin health monitoring and follow-up.

The project combines an offline Raspberry Pi-based prototype with a web-based clinician portal concept to support image assessment, visual tracking, and structured follow-up.

> **Project status:** Prototype / Proof of Concept  
> **Developer:** Independent Biomedical Engineering Graduate

---

## Project Overview

DermaAssist AI was developed to explore how accessible hardware and software technologies can be integrated into a system for documenting skin conditions and monitoring visual changes over time.

The prototype includes:

- An offline skin image assessment interface.
- AI-assisted image classification using a pre-trained model.
- Image processing and region-of-interest (ROI) handling.
- Before-and-after image comparison.
- Local patient and assessment record management.
- Treatment and follow-up tracking.
- PDF report generation.
- A web-based clinician portal demonstration.

## System Architecture

The project consists of two main components:

### 1. Offline Hardware Prototype

The hardware prototype is built around a **Raspberry Pi 5 (8GB RAM)** and a camera module.

The software uses Python and includes:

- **Python:** Application development and system integration.
- **Tkinter:** Full-screen graphical user interface.
- **Picamera2:** Camera integration.
- **OpenCV:** Image processing, ROI handling, and visual comparison.
- **SQLite:** Local database management.
- **AI Model:** Integration of a pre-trained skin-condition classification model.

The system is designed to perform its main prototype operations locally without requiring an internet connection.

### 2. Web-Based Clinician Portal

A separate web demonstration explores a digital follow-up workflow for clinicians.

The demonstration includes:

- Patient record viewing.
- AI-generated assessment suggestions.
- Physician review and confirmation.
- Clinical notes and treatment documentation.
- Follow-up management.

The web demonstration uses synthetic data and is intended for workflow demonstration only.

## Key Features

| Feature            |              Description                   |
| AI Scan            | AI-assisted skin image classification      |
| Skin Tracker       | Records and visual follow-up               |
| Image Comparison   | Before-and-after image comparison          |
| Treatment Tracking | Treatment and follow-up documentation      |
| PDF Reports        | Generation of assessment reports           |
| Offline Operation  | Local processing and storage               |
| Clinician Portal   | Web-based follow-up workflow demonstration |

## Web Demo Access & User Roles

The DermaAssist AI web demonstration provides role-based access with different permission levels.

### 1. Doctor – Full Access

**Username:** `dr_demo`

**Permissions:**
- Patient registration.
- AI-assisted skin scan.
- Clinical review and sign-off.
- Treatment history management.
- PDF and FHIR export.
- Audit log access.

### 2. Reviewer – Read-Only Access

**Username:** `reviewer`
**Password** "Reader_Pass2026"

**Permissions:**
- View synthetic patient records.
- Review follow-up image comparisons.
- Explore non-diagnostic assessment reports.
- View the platform's workflow and interface without modifying patient records.

**Reviewer Access:** Demo credentials can be requested from the project developer.

### Important Notes

- The web demonstration uses synthetic data only.
- Reviewer accounts have read-only permissions.
- The Raspberry Pi 5 prototype operates locally and does not require user login.
- The web demonstration and hardware prototype are separate components of the project.
- DermaAssist AI is a research prototype, not a clinically validated diagnostic medical device.


## AI Model

The prototype integrates an existing pre-trained model:

**Model:** Skin Condition Classifier
(https://huggingface.co/avirajatfunstop/skin-condition-classifier)

**Source:** Hugging Face  
**Model author:** As credited in the original model card.

The model was integrated into the system; it was not developed or trained from scratch by the project developer.

The model's original documentation and license should be consulted for details regarding its intended use, limitations, and redistribution.


## Hardware Components

- Raspberry Pi 5 (8GB RAM)
- Raspberry Pi Camera
- Supporting hardware and peripherals required for the prototype

## Technology Stack

- Python
- OpenCV
- Tkinter
- Picamera2
- SQLite
- Raspberry Pi
- Pre-trained AI model

## Project Demonstration

**Hardware Prototype:**  
<img width="896" height="1200" alt="Prototype" src="https://github.com/user-attachments/assets/133b6779-60cc-4e6e-953a-24fd7ade54f8" />

**Web Demo:**  
https://dermaassistweb-roaaghanem.streamlit.app/


## Screenshots

1. Main dashboard.
<img width="783" height="393" alt="Main dashboard" src="https://github.com/user-attachments/assets/6be25e51-e731-4ab0-8b12-246d99da2161" />

2. AI Scan interface.
<img width="673" height="396" alt="AI Scan interface" src="https://github.com/user-attachments/assets/6e64de31-546b-48b7-988f-6367867aa2c5" />

3. Skin Tracker.
<img width="651" height="325" alt="Skin Tracker" src="https://github.com/user-attachments/assets/9cc9f06a-12da-45ee-9470-19942eff8e8d" />

4. Before-and-after image comparison.
<img width="651" height="325" alt="Skin Tracker" src="https://github.com/user-attachments/assets/a587ae05-ad12-4604-9b0a-15c968ae991f" />

5. Treatment tracking interface.
<img width="623" height="358" alt="Treatment tracking interface" src="https://github.com/user-attachments/assets/474a2dd4-105c-4931-bfca-52b90fb487ad" />

6. PDF report.
<img width="581" height="804" alt="PDF report" src="https://github.com/user-attachments/assets/8c1e715c-7e7d-4bf4-a5c2-d205357be522" />



## Development and Contribution

This is an independently developed biomedical engineering prototype.

The project involves system integration, software development, hardware interfacing, image processing, and the integration of an existing AI model.

## Limitations and Medical Disclaimer

DermaAssist AI is a research and demonstration prototype.

It is not a clinically validated medical device and must not be used to diagnose skin diseases or make treatment decisions.

AI-generated outputs are experimental suggestions and should not replace professional medical evaluation.

Further development, testing, and clinical validation would be required before any real-world clinical application.

## Intellectual Property and Third-Party Components

Original project code, documentation, and implementation are maintained by the project developer, subject to applicable third-party licenses.

The integrated AI model and external software components remain subject to their respective authors' rights and licenses.

Please refer to the original model card and component documentation before reuse or redistribution.

---

**Developed as an independent Biomedical Engineering project.**
