FilterBot Backend API 🚀

This is the backend API for FilterBot — a machine learning-based spam detection system.

🧠 Tech Stack

Python

Flask

scikit-learn

TF-IDF Vectorizer

Naive Bayes / Logistic Regression

📡 API Endpoint
POST /predict

Request Body:

{
  "message": "You have won 5000 dollars"
}

Response:

{
  "prediction": "Spam",
  "confidence": 97.23
}
▶ Run Locally
pip install -r requirements.txt
python app.py

API runs at:

http://127.0.0.1:5000