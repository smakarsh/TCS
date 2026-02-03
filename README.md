Fake News Detection System

This project is a **Fake News Detection System** built using **Natural Language Processing (NLP)** and **Machine Learning**.  
It classifies news text as **Fake** or **Real** using a trained **Logistic Regression** model and provides a simple **Streamlit web application** for easy user interaction.


Project Overview

Fake news has become a major challenge in the digital era, spreading misinformation rapidly across online platforms.  
This project aims to automatically detect fake news articles based on their **textual content** by applying NLP techniques and machine learning algorithms.

The system performs the following steps:
- Cleans and preprocesses news text
- Converts text into numerical features using **TF-IDF**
- Trains a **Logistic Regression** classifier
- Evaluates the model using standard performance metrics
- Deploys the model using a **Streamlit web app**


Machine Learning Pipeline

Dataset Loading
- Dataset used: `Fake_news_content_detection.csv`
- Removed unnecessary columns
- Created binary labels:
  - `0` → Fake News  
  - `1` → Real News  

Text Preprocessing
- Converted text to lowercase
- Removed punctuation and special characters
- Removed stopwords using **NLTK**

Feature Extraction
- **TF-IDF Vectorizer**
- Maximum features: `5000`
- N-grams: **Unigrams and Bigrams**

Model Training
- Algorithm: **Logistic Regression**
- Train-test split: **80% training / 20% testing**

Model Evaluation
- Accuracy Score
- Classification Report
- Confusion Matrix visualization


 Model Saving
- Trained model saved as: `fake_news_model.pkl`
- TF-IDF vectorizer saved as: `tfidf_vectorizer.pkl`

These files are later used in the Streamlit application for real-time predictions.


Model Performance

The model is evaluated using the following metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

These metrics help assess how effectively the model distinguishes between fake and real news articles.


 Streamlit Web Application

A simple and interactive **Streamlit web app** allows users to:
- Enter a news statement
- Click the **Check News** button
- Instantly see whether the news is predicted as **Fake** or **Real**

 App Features
- Clean and user-friendly interface
- Real-time predictions
- Input validation for better user experience


 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Streamlit
- Pickle


Project Structure
├── fake news.ipynb
├── Fake_news_content_detection.csv
├── fake_news_model.pkl
├── tfidf_vectorizer.pkl
├── app.py
├── README.md


How to Run the Project

Install Dependencies

pip install streamlit scikit-learn nltk pandas matplotlib
Run the Streamlit App

streamlit run app.py
Open in Browser

Streamlit will open automatically, or visit:

http://localhost:8501
Future Improvements

Use deep learning models (LSTM, BERT)
Add confidence scores to predictions
Improve dataset balance
Deploy the app on cloud platforms
Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

License

This project is for educational purposes.

If you found this project useful, consider giving it a star on GitHub.
