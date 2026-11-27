# Skin Cancer Detection

A machine-learning web application that analyzes an uploaded skin-lesion image and returns a model prediction for melanoma screening support.

> **Medical disclaimer:** This project is an educational demonstration, not a diagnostic device. It must not be used as a substitute for professional medical evaluation, diagnosis, or treatment. Consult a qualified healthcare professional for medical concerns.

## Overview

The application provides a simple upload workflow for testing an image-classification model through a web interface. It demonstrates how computer-vision models can be integrated into a Flask application for early-screening research.

## Features

- Upload a skin-lesion image through a web interface
- Generate a melanoma-related model prediction
- Responsive frontend built for desktop and mobile use
- Container-ready project setup

## Technology Stack

Python · Flask · TensorFlow/Keras · Scikit-learn · HTML/CSS/JavaScript · Docker

## Getting Started

### Prerequisites

- Python 3.9 or later
- pip

### Installation

```bash
git clone https://github.com/Akashshiva/Skin_Cancer_Detection.git
cd Skin_Cancer_Detection
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

### Run Locally

Use the repository's application entry point after installing dependencies:

```bash
python app.py
```

Then open the local address printed in the terminal and upload a supported image.

## Responsible Use and Limitations

- Model output is probabilistic and can be wrong.
- Dataset composition, image quality, lighting, and skin-tone representation can affect results.
- Clinical validation, human review, privacy controls, and regulatory review are required before any real-world healthcare use.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
