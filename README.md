# Fake News Detection using LSTM

## Overview
This project builds a **Fake News Detection System** using **Deep Learning (LSTM - Long Short-Term Memory)**. The model is trained on real and fake news articles, performs text preprocessing, and classifies news content as either **Real** or **Fake**.

## Features
- Data loading and exploration
- Text preprocessing and cleaning
- Word Cloud visualization
- Fake vs Real news analysis
- Tokenization and sequence padding
- LSTM-based deep learning model
- Model training and evaluation
- Accuracy and classification metrics

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- NLTK
- TensorFlow / Keras
- Scikit-learn
- WordCloud

## Dataset
The notebook uses the Fake and Real News datasets available from:
- Fake News Dataset
- Real News Dataset

Data is loaded directly from online CSV sources.

## Project Workflow
1. Import required libraries.
2. Load fake and real news datasets.
3. Perform exploratory data analysis (EDA).
4. Clean and preprocess text data.
5. Merge datasets and create labels.
6. Tokenize text and create sequences.
7. Split data into training and testing sets.
8. Build and train an LSTM model.
9. Evaluate model performance.
10. Predict whether a news article is real or fake.

## Model Architecture
- Embedding Layer
- LSTM Layer
- Dense Layers
- Binary Classification Output

## Results
The model is evaluated using:
- Accuracy Score
- Classification Report
- Training and Validation Metrics

## How to Run

### Clone the Repository
```bash
git clone https://github.com/your-username/fake-news-detection.git
cd fake-news-detection
```

### Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn nltk tensorflow scikit-learn wordcloud
```

### Launch Jupyter Notebook
```bash
jupyter notebook
```

Open:
```text
Another_copy_of_Fake_News.ipynb
```

## Future Improvements
- Use Bi-LSTM architecture
- Hyperparameter tuning
- Deploy as a web application
- Add Transformer/BERT models for improved accuracy

## Author
Satyam Arya

---
If you found this project useful, consider giving the repository a ⭐.
