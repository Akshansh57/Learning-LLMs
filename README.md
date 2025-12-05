LLM Practice with NLP, RNN, LSTM, and Transformers

This repository contains practice notebooks for learning large language models (LLMs) from the basics of NLP to RNNs, LSTMs, and Transformers. It demonstrates letter-level and word-level tokenization, use of GloVe embeddings, and simple model implementations for educational purposes.

📂 Project Structure
/
├── RNN_practice.ipynb            # RNN model example
├── LSTM_practice.ipynb           # LSTM model with GloVe embeddings
├── Transformer_NLP.ipynb         # Transformer-based NLP example with GloVe embeddings
└── README.md

🛠 Features

RNN, LSTM, and Transformer models implemented in Jupyter notebooks.

Latter two notebooks use 50-dimensional GloVe embeddings.

Allows custom training data by providing path to a text file in the notebook.

Parameters can be adjusted based on your hardware and available resources.

Designed for learning and experimentation, not production use.

🔧 Requirements

Python 3.x

Jupyter Notebook

Libraries: numpy, pandas, torch, torchtext, transformers (install via pip)

GloVe embeddings (50-dimensional recommended)

Download GloVe embeddings here: https://nlp.stanford.edu/projects/glove/

⚠️ If you use embeddings with a different dimension, update the model parameters in the notebooks accordingly.

📝 Usage

Place your training document (text file) somewhere on your system.

Update the file path in the notebook where indicated.

Update the GloVe embeddings path if needed.

Adjust model parameters based on your available computational resources.

Run the notebook cells to train and experiment.

Note: These models are lightweight and work with limited data. With more data and resources, you can train larger models for personal use.

⚠️ Notes

This repository is primarily for learning and practice.

No pretrained models or production-ready pipelines are included.

Training results depend on the size of your dataset and available computation.
