# 🧠 LSTM Next Word Prediction

A Deep Learning project that predicts the next word in a sentence using an **LSTM (Long Short-Term Memory)** network built with TensorFlow/Keras.

The project demonstrates the complete NLP pipeline—from text preprocessing and sequence generation to training recurrent neural networks and generating text.

---

## 🚀 Features

- Text preprocessing
- Tokenization using Keras Tokenizer
- Vocabulary creation
- Sequence generation
- Sequence padding
- One-hot encoding
- SimpleRNN implementation
- LSTM implementation
- Next-word prediction
- Multi-word text generation
- Saved trained model and tokenizer

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Pickle

---

## 📂 Repository Structure

```
lstm_next_word/
│── LSTM.ipynb
│── lstm_model.h5
│── tokenizer.pkl
│── max_len.pkl
│── requirements.txt
│── LICENSE
└── README.md
```

---

## 🔄 Workflow

```
Dataset
      │
      ▼
Text Cleaning
      │
      ▼
Tokenizer
      │
      ▼
Vocabulary
      │
      ▼
Input-Output Sequence Generation
      │
      ▼
Padding
      │
      ▼
One-Hot Encoding
      │
      ▼
SimpleRNN Model
      │
      ▼
LSTM Model
      │
      ▼
Model Training
      │
      ▼
Next Word Prediction
      │
      ▼
Sentence Generation
```

---

## 🧠 Model Architecture

```
Embedding Layer

      │

LSTM (128 Units)

      │

Dense Layer

      │

Softmax Output
```

---

## 📊 Notebook Includes

- Data preprocessing
- Vocabulary creation
- Training sequence generation
- SimpleRNN implementation
- LSTM implementation
- Model comparison
- Next-word prediction
- Text generation
- Saving trained artifacts

---

## 📦 Installation

```bash
git clone https://github.com/shivamparihari-46/lstm_next_word.git

cd lstm_next_word

pip install -r requirements.txt
```

---

## ▶️ Run

Open the notebook:

```
LSTM.ipynb
```

Execute all cells to:

- preprocess the dataset
- train the models
- save the trained model
- generate next-word predictions

---

## 📁 Saved Files

| File | Purpose |
|------|---------|
| `lstm_model.h5` | Trained LSTM model |
| `tokenizer.pkl` | Saved tokenizer |
| `max_len.pkl` | Maximum sequence length |

---

## 📌 Future Improvements

- GRU implementation
- Bidirectional LSTM
- Beam Search decoding
- Transformer-based language model
- Training on a larger corpus

---

## 👨‍💻 Author

**Shivam Parihari**

B.Tech Information Technology  
Veer Surendra Sai University of Technology (VSSUT)

---

⭐ If you found this project useful, consider giving it a star.<br>
❤️Thanks for Visiting 