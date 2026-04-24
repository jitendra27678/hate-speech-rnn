# Hate Speech Classification using Simple RNN

## 📌 Problem Statement

The goal of this project is to build a binary classifier that can detect hate speech in tweets using a Simple Recurrent Neural Network (RNN).

---

## 📂 Dataset

The dataset contains tweets and corresponding labels:

* 0 → Non-hate speech
* 1 → Hate speech

---

## 🧹 Data Preprocessing

The following preprocessing steps were applied:

* Converted text to lowercase
* Removed @mentions
* Removed URLs
* Removed special characters and numbers
* Removed extra spaces

---

## 🔤 Tokenization & Vocabulary

* Used Keras Tokenizer
* Limited vocabulary to top 5000 words
* Added `<OOV>` token for unknown words
* Applied padding to sequences (max length = 25)

---

## 🔢 Train-Test Split

* Split data into 80% training and 20% testing
* Used stratified sampling to maintain label distribution

---

## 🧠 Model Architecture

* Embedding Layer (64 dimensions)
* SimpleRNN Layer (64 units)
* Dense Output Layer (Sigmoid activation)

---

## ⚙️ Training Details

* Loss Function: Binary Crossentropy
* Optimizer: Adam
* Epochs: 10
* Batch Size: 32

---

## 📊 Results

* Test Accuracy: 0.9233536680744564

* Evaluation Metrics:

  * Confusion Matrix
  * F1 Score

---

## 🚀 Conclusion

The Simple RNN model successfully learned patterns in text data and was able to classify hate speech with good accuracy.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* TensorFlow / Keras
