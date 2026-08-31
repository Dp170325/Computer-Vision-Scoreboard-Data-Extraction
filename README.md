# Computer Vision Scoreboard Data Extraction

## 📌 Project Overview

This project is a simple Computer Vision system that automatically extracts scoreboard information from a sports video.

The system processes selected video frames, detects the scoreboard region, crops the scoreboard, preprocesses the image, applies OCR, and converts the recognized values into structured scoreboard data.

## 🎯 Objective

To automatically extract useful scoreboard information from a sports video without manually reading the scoreboard frame by frame.

## 🔄 System Workflow

```text
Input Video
     ↓
Frame Extraction
     ↓
Scoreboard Detection
     ↓
Scoreboard Cropping
     ↓
Image Preprocessing
     ↓
OCR
     ↓
Data Cleaning
     ↓
Final Scoreboard Data
```

## 🛠️ Technologies Used

* Python
* OpenCV
* Tesseract OCR
* pytesseract
* NumPy
* pandas
* Streamlit

## ✨ Features

* Upload a sports video
* Process selected frames instead of every frame
* Detect and crop the scoreboard
* Preprocess the scoreboard image
* Extract scoreboard numbers using OCR
* Remove duplicate scoreboard values
* Display extracted data
* Export results as CSV
* Simple Streamlit interface for demonstration

## 📂 Project Structure

```text
Computer-Vision-Scoreboard-Data-Extraction/
│
├── app.py
├── README.md
├── requirements.txt
│
└── src/
    ├── main.py
    ├── scoreboard_detector.py
    ├── ocr_extractor.py
    └── data_cleaner.py
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Dp170325/Computer-Vision-Scoreboard-Data-Extraction.git
```

### 2. Open the project

```bash
cd Computer-Vision-Scoreboard-Data-Extraction
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Tesseract OCR

Tesseract OCR is required for text and number recognition.

On Windows, install Tesseract OCR and make sure the executable is available at:

```text
C:\Program Files\Tesseract-OCR\tesseract.exe
```

The project is configured to use this path.

## ▶️ Running the Application

Start the Streamlit application:

```bash
python -m streamlit run app.py
```

Then open the local Streamlit URL shown in the terminal.

## 🎥 Input Video

The project was tested using the provided bowling scoreboard video.

Input video:

[bowling_scoreboard.mp4](https://drive.google.com/file/d/1kOlGWIKTqkn6T_iLvBeZ51XTndfqTwIl/view?usp=sharing)

## 📊 Output

The application displays:

1. Input video
2. Detected scoreboard
3. Cropped scoreboard
4. OCR processing
5. Structured scoreboard data
6. Downloadable CSV output

Example:

```text
Player    Score
J         31
V         28
P         54
T         40
```

## 🧠 Approach

The scoreboard in the supplied video has a relatively stable position and layout. Therefore, a simple OpenCV-based region extraction approach is used instead of a complex deep-learning object detection model.

The cropped scoreboard is enlarged and converted to a high-contrast image before OCR. The relevant score regions are then read individually.

## 🔁 Duplicate Prevention

The scoreboard may remain unchanged across multiple video frames.

The system compares the newly extracted values with the previous scoreboard values and stores only meaningful changes.

## 📈 Final Result

The extracted scoreboard information is displayed in a structured table and can be downloaded as a CSV file.

## 👨‍💻 Author

Deepika Patel
CSE-Data Science
OIST,Bhopal




