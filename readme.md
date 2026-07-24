# 🧠 Next Word Predictor using LSTM

A deep learning-based **Next Word Prediction** application built using **TensorFlow/Keras LSTM**. The model learns language patterns from a dataset of motivational quotes and predicts the most probable next word based on the given input sequence.

---

## 🚀 Features

- Text preprocessing (lowercase & punctuation removal)
- Tokenization using Keras Tokenizer
- Vocabulary creation
- Sequence generation for language modeling
- Padding of variable-length sequences
- One-hot encoding of target words
- Embedding + LSTM based neural network
- Next-word prediction
- Interactive Streamlit web application

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Streamlit
- Pickle

---

## 📂 Project Structure

```
Next_token_predictor/
│── streamlit.py
│── Next_Word_Predictor.ipynb
│── lstm_model.keras
│── tokenizer.pkl
│── max_len.pkl
│── requirements.txt
└── README.md
```

---

## ⚙️ Workflow

```
Dataset
   │
   ▼
Text Preprocessing
(Lowercase + Remove Punctuation)
   │
   ▼
Tokenizer
(Build Vocabulary)
   │
   ▼
Text to Integer Sequences
   │
   ▼
Generate Input-Output Pairs
   │
   ▼
Padding
   │
   ▼
One-Hot Encoding
   │
   ▼
Embedding Layer
   │
   ▼
LSTM Layer
   │
   ▼
Dense + Softmax
   │
   ▼
Next Word Prediction
```

---

## 🧠 Model Architecture

```
Embedding Layer
(Input Dim = 10000, Output Dim = 50)

        │

LSTM (128 Units)

        │

Dense Layer (10000 Units)

        │

Softmax
```

---

## 📊 Data Preprocessing

- Converted text to lowercase
- Removed punctuation
- Created vocabulary using Keras Tokenizer
- Converted text into integer sequences
- Generated input-output pairs
- Applied pre-padding for equal-length sequences
- One-hot encoded target labels

---

## 💻 Installation

```bash
git clone https://github.com/your-username/Next-Word-Predictor.git

cd Next-Word-Predictor

pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run streamlit.py
```

---

## 🎯 Example

**Input**

```
the world
```

**Predicted Next Word**

```
as
```

---

## 📌 Future Improvements

- Bidirectional LSTM
- GRU implementation
- Beam Search decoding
- Transformer/GPT-based text generation
- Larger training corpus

---

## 👨‍💻 Author

**Shivam Parihari**

B.Tech Information Technology  
Veer Surendra Sai University of Technology (VSSUT)

---

⭐ If you like this project, don't forget to star the repository!