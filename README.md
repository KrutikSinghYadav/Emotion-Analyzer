# Final Project
# Emotion Detection Application using Watson NLP & Flask

This repository contains the Final Project for the IBM Coursera Course **Developing AI Applications with Python and Flask**.

The project implements a web-based application that analyzes user-provided text to detect emotions using the **IBM Watson NLP EmotionPredict** service. It parses emotion scores for **anger**, **disgust**, **fear**, **joy**, and **sadness**, identifies the **dominant emotion**, and displays formatted results via a Flask web application.

---

## 🌟 Features

- **IBM Watson NLP Integration**: Communicates with the Watson NLP EmotionPredict service endpoint.
- **Emotion Scoring & Dominant Emotion**: Extracts individual scores for 5 primary emotions and computes the dominant emotion.
- **Error Handling**: Gracefully handles blank or invalid inputs (HTTP status 400), returning `None` for emotion scores and rendering user-friendly error messages.
- **Interactive Web Interface**: Provides an HTML/JavaScript web page served by Flask where users can submit statements for real-time analysis.
- **Automated Unit Testing**: Includes a `unittest` suite validating emotion detection logic against key test cases.

---

## 📡 Watson NLP API Specifications

- **URL**: `https://sn-watson-emotion.labs.skills.network/v1/watson.runtime.nlp.v1/NlpService/EmotionPredict`
- **Headers**:
  ```json
  {
    "grpc-metadata-mm-model-id": "emotion_aggregated-workflow_lang_en_stock"
  }
  ```
- **Input JSON Payload**:
  ```json
  {
    "raw_document": {
      "text": "text_to_analyze"
    }
  }
  ```

---

## 📂 Project Structure

```text
oaqjp-final-project-emb-ai/
├── EmotionDetection/                # Package directory
│   ├── __init__.py                  # Package initialization & export
│   └── emotion_detection.py         # Core emotion_detector function logic
├── static/
│   └── mywebscript.js               # JavaScript for AJAX requests to backend
├── templates/
│   └── index.html                   # Main web page interface
├── emotion_detection.py             # Root wrapper for EmotionDetection package
├── server.py                        # Flask web application server
├── test_emotion_detection.py        # Unit test suite
└── README.md                        # Project documentation
```

---

## 🛠️ Prerequisites & Installation

1. Ensure **Python 3** is installed:
   ```bash
   python3 --version
   ```

2. Install required Python packages:
   ```bash
   pip install flask requests
   ```

---

## 🚀 How to Run

Navigate into the project directory first:
```bash
cd oaqjp-final-project-emb-ai
```

### 1. Run the Flask Web Application
```bash
python3 server.py
```
Open your web browser and navigate to:
```text
http://localhost:5000
```
Enter any statement into the text area and click **Run Sentiment Analysis** to see the results.

### 2. Run the Unit Test Suite
To verify emotion detection classifications:
```bash
python3 test_emotion_detection.py
```

### 3. Quick Command-Line Test
To test `emotion_detector` directly from the terminal:
```bash
python3 -c "from EmotionDetection import emotion_detector; print(emotion_detector('I am glad this happened'))"
```

---

## 📊 Output Examples

### Function Return Dictionary Format
```python
{
    'anger': 0.01,
    'disgust': 0.01,
    'fear': 0.01,
    'joy': 0.95,
    'sadness': 0.01,
    'dominant_emotion': 'joy'
}
```

### Web Application Server Response
> *For the given statement, the system response is 'anger': 0.01, 'disgust': 0.01, 'fear': 0.01, 'joy': 0.95 and 'sadness': 0.01. The dominant emotion is joy.*

### Invalid / Blank Input Response
> *Invalid text! Please try again!*
