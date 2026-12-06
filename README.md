# Emotion Detector

An AI-based web application that analyses customer feedback and detects the emotion
expressed in it (anger, disgust, fear, joy and sadness), together with the dominant emotion.

The application uses the Watson NLP library (EmotionPredict service) and is deployed as a
web application with Flask.

## Project structure

- `EmotionDetection/` - the emotion detection package
  - `emotion_detection.py` - the `emotion_detector` function that calls the Watson NLP service
  - `__init__.py` - makes the folder a Python package
- `server.py` - Flask web server (route `/emotionDetector`)
- `test_emotion_detection.py` - unit tests
- `templates/`, `static/` - the web interface

## Run

```bash
python3 -m pip install requests flask
python3 server.py
```

Open the application on port 5000 and enter a text to analyse.

## Test

```bash
python3 -m unittest -v test_emotion_detection
```
