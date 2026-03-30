Sentiment Analysis of Product Reviews

Project Overview
This project focuses on classifying customer product reviews into **Negative, Neutral, and Positive sentiments** using both traditional machine learning and deep learning approaches.
It compares:
SVM with TF-IDF(baseline model)
DistilBERT(transformer-based model)

A Flask-based API is built to deploy the trained models for real-time predictions.

Features

* Text preprocessing and sentiment labeling
* Traditional ML model using SVM
* Deep Learning model using DistilBERT
* Model performance comparison
* Visualization of results
* Deployment using Flask API

Project Structure
project/
│
├── code.ipynb                                         # Model training & evaluation
├── app.py                                             # Flask API
├── svm_model.pkl                                      # Saved SVM model
├── tfidf_vectorizer.pkl                               # Saved TF-IDF vectorizer
├── tokenizer.json,tokenizer_config.json               # Saved BERT model & tokenizer
└── README.md                                          # Project documentation

Installation

1. Clone the repository

git clone https://github.com/swethahpvt/Sentimental-Analysis-of-Product-Reviews

 2. Install dependencies

pip install pandas scikit-learn torch transformers flask joblib matplotlib
Model Training

Run the notebook:
code.ipynb
This includes:

* Data preprocessing
* SVM training
* BERT fine-tuning
* Accuracy comparison
Model Deployment

The trained machine learning and deep learning models are deployed using a Flask-based REST API to enable real-time sentiment prediction.

 Model Saving
Models are saved as:

* svm_model.pkl
* tfidf_vectorizer.pkl
* bert_model/
Running the Flask API
Start the server:
python app.py
Server runs at:
http://127.0.0.1:5000/
API Usage

Endpoint:

POST /predict
Request (JSON):

json
{
  "text": "This product is amazing"
}


Response:

json
{
  "text": "This product is amazing",
  "svm_prediction": "Positive",
  "bert_prediction": "Positive"
}
Results

* SVM performs well on smaller datasets
* BERT provides contextual understanding
* Accuracy comparison shows trade-offs between speed and performance
Technologies Used

* Python
* Pandas
* Scikit-learn
* PyTorch
* Transformers
* Flask
* Matplotlib
Conclusion

This project demonstrates how both traditional and deep learning models can be applied to sentiment analysis. While SVM performs efficiently on smaller datasets, BERT has the potential to outperform with larger data and full fine-tuning.
Future Improvements

* Use larger datasets for better BERT performance
* Deploy API online (Render / Railway)
* Add frontend UI for user interaction
* Optimize model performance further
Author
Swetha Babu
