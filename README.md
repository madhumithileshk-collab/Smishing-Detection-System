# Smishing Detection System

A machine learning-based web application designed to identify suspicious SMS messages and detect potential smishing (SMS phishing) attempts.

## Project Overview

Smishing Detection System analyzes SMS messages and classifies them into two categories:

- **Ham:** Normal SMS message.
- **Smish:** Suspicious SMS message that may contain phishing attempts.

The application provides a simple web interface where users can enter a message and view the prediction result.

## Features

- SMS message classification.
- Machine learning-based prediction.
- Text preprocessing.
- TF-IDF feature extraction.
- User-friendly web interface.
- Support and About pages.

## Technologies Used

- Python
- Flask
- TensorFlow
- Scikit-learn
- NumPy
- Pandas
- HTML
- CSS
- JavaScript

## Project Structure

```text
Smishing-Detection-System/
│
├── app.py
├── smish_model.h5
├── smish_model_backup.h5
├── tfidf_vec.pkl
├── smishproject.py.py
├── smsdataset
├── README.md
│
├── static/
│   ├── smish.css
│   └── WhatsApp Image 2025-04-11 at 14.38.27.jpeg
│
└── templates/
    ├── web.html
    ├── about.html
    ├── support.html
    ├── C.html
    └── result.html
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/madhumithileshk-collab/Smishing-Detection-System.git
```

2. Open the project folder.

3. Install the required dependencies:

```bash
pip install Flask==2.3.3 numpy==1.23.5 pandas==1.5.3 scikit-learn==1.6.1 tensorflow==2.16.1 nltk==3.8.1
```

4. Run the application:

```bash
python app.py
```

5. Open your browser and visit:

```text
http://127.0.0.1:5000
```

## How It Works

1. User enters an SMS message.
2. The application preprocesses the input text.
3. TF-IDF converts the text into numerical features.
4. The trained machine learning model analyzes the features.
5. The application displays the prediction as Ham or Smish.

## Developer

**Mithilesh K**

GitHub: https://github.com/madhumithileshk-collab

## Disclaimer

This project is developed for educational purposes. Its predictions are not guaranteed to identify every phishing message correctly.
