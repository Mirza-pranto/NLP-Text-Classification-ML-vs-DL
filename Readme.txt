# Multi-Class Text Classification of QA Pairs 🚀

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)](https://www.tensorflow.org/)
[![NLTK](https://img.shields.io/badge/NLP-NLTK%20%7C%20Gensim-green)]()

## 📌 Project Overview
This project investigates the effectiveness of traditional machine learning models versus deep learning architectures for multi-class Question-Answer (QA) text classification. 

Using a balanced dataset of **93,333 QA pairs** across ten categories, we engineered a comprehensive NLP pipeline to evaluate 9 different model configurations. Our findings demonstrate that gated recurrent mechanisms combined with dense semantic embeddings are critical for sequential text classification.

📄 **[Read the full research paper/report here](./docs/440.pdf)**

## 🧠 Methodology & Architectures
We applied a rigorous preprocessing pipeline that included HTML noise removal, text normalization, and numerical representation using **TF-IDF** and **Skip-gram Word2Vec** embeddings.

The following models were trained and evaluated:
* **Traditional ML:** Logistic Regression, Feed-Forward Neural Networks (FFNN)
* **Recurrent Neural Networks:** SimpleRNN, LSTM, GRU
* **Bidirectional Variants:** Bi-LSTM, Bi-GRU

## 📊 Key Results
Deep learning models featuring gated architectures significantly outperformed simpler linear baselines. 

* **Best Performing Model:** Gated Recurrent Unit (GRU)
* **Peak Accuracy:** 71.44% 🏆
* **Observation:** SimpleRNN models struggled to capture long-range dependencies due to the vanishing gradient problem, while traditional linear models remained strong baselines for high-dimensional sparse data (TF-IDF).

## 💻 Installation and Usage

1. Clone the repository:
   ```bash
   git clone [https://github.com/YourUsername/MultiClass-Text-Classification.git](https://github.com/YourUsername/MultiClass-Text-Classification.git)
   cd MultiClass-Text-Classification