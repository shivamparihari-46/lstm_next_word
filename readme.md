# 🧠 Next Word Prediction using LSTM

A Deep Learning project that predicts the **next word** in a sentence using an **LSTM (Long Short-Term Memory)** neural network. The model is trained on a corpus of motivational quotes and learns sequential language patterns to generate the most probable next word.

---

## 🚀 Features

- Text preprocessing (lowercasing & punctuation removal)
- Tokenization using Keras Tokenizer
- Vocabulary generation
- Sequence creation for language modeling
- Pre-padding of variable-length sequences
- One-hot encoding of target words
- LSTM-based neural network
- Predicts the next word from a given input sequence
- Saved trained model for inference

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Pickle

---

## 📂 Project Structure

```
lstm_next_word/
│── LSTM.ipynb
│── lstm_model.h5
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
Text Cleaning
(Lowercase + Remove Punctuation)
   │
   ▼
Tokenization
   │
   ▼
Vocabulary Creation
   │
   ▼
Generate Input-Output Sequences
   │
   ▼
Sequence Padding
   │
   ▼
One-Hot Encode Target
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
(Input Dimension = Vocabulary Size)

        │

LSTM (128 Units)

        │

Dense Layer

        │

Softmax Output
```

---

## 📊 Data Preprocessing

- Converted text to lowercase
- Removed punctuation
- Created vocabulary using Keras Tokenizer
- Converted text into integer sequences
- Generated input-output training pairs
- Applied pre-padding
- One-hot encoded target labels

---

## ▶️ Installation

```bash
git clone https://github.com/shivamparihari-46/lstm_next_word.git

cd lstm_next_word

pip install -r requirements.txt
```

---

## 🚀 Run the Notebook

Open the notebook and execute all cells:

```
LSTM.ipynb
```

The notebook will:
- Preprocess the text
- Train the LSTM model
- Save the trained model
- Predict the next word for a given input

---

## 💡 Example

**Input**

```
the world
```

**Predicted Next Word**

```
as
```

*(Prediction depends on the trained model and dataset.)*

---

## 📌 Future Improvements

- Bidirectional LSTM
- GRU-based language model
- Beam Search decoding
- Transformer-based next-word prediction
- Training on a larger text corpus

---

## 👨‍💻 Author

**Shivam Parihari**

B.Tech Information Technology  
Veer Surendra Sai University of Technology (VSSUT)

---

⭐ If you found this project useful, consider giving it a star!