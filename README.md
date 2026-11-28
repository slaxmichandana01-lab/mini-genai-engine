# 🚀 Build a Mini GenAI Engine: From Text to Next-Token Prediction

## 📌 Project Overview

This project demonstrates the fundamental concepts behind Generative AI and Large Language Models (LLMs) by implementing a simplified next-token prediction pipeline using Python.

It explains how text is converted into tokens, numerical representations, processed through neural computations, and used to predict the next token.

## 🎯 Project Objective

To understand the core mechanics of a simplified language-generation pipeline through a hands-on implementation.

## 🛠️ Technologies Used

- Python
- NumPy
- Matplotlib
- Google Colab
- Neural Network Fundamentals

## ⚙️ Project Workflow

Text → Tokenization → Vocabulary Construction → Token IDs → Embeddings → Context Vector → Weighted Sum → ReLU → Logits → Softmax → Probability Distribution → Greedy Decoding → Text Generation

## ✨ Key Features

- Word-level tokenization
- Vocabulary construction and token-to-ID mapping
- Embedding matrix creation
- Context vector generation
- Neural network computations using weights and biases
- ReLU activation
- Logits calculation
- Softmax probability distribution
- Greedy decoding for next-token selection
- Autoregressive text generation
- Temperature-based probability demonstration
- Reusable next-token prediction function

## 📂 Project Structure

```text
mini-genai-engine/
│
├── mini_genai_engine.ipynb
├── README.md
├── requirements.txt
└── assets/
    ├── architecture.png
    └── project_workflow.png
```

## ▶️ How to Run

1. Clone this repository.
2. Open `mini_genai_engine.ipynb` using Google Colab or Jupyter Notebook.
3. Install the required libraries if needed.
4. Execute the notebook cells sequentially.
5. Experiment with different input prompts and observe next-token predictions.

## 🧠 Concepts Learned

- Tokenization and vocabulary construction
- Token IDs and embeddings
- Context representation
- Weight matrices and bias
- Neural computations and activation functions
- Logits and softmax
- Probability distributions
- Greedy decoding
- Autoregressive generation
- Temperature

## ⚠️ Important Note / Limitations

This is a conceptual educational implementation, not a trained Large Language Model.

The embeddings and neural network weights are randomly initialized. Therefore, generated tokens and predictions are illustrative and are not expected to be linguistically meaningful.

Real LLMs use trained parameters, large datasets, optimization, backpropagation, and more advanced architectures such as Transformers.

## 🚀 Future Enhancements

- Implement a bigram language model.
- Add cross-entropy loss.
- Implement gradient descent and backpropagation.
- Explore Top-K and Top-P sampling.
- Compare ReLU and GELU activation functions.
- Implement a simple attention mechanism.
- Build a miniature Transformer block.

## 👩‍💻 Author

**Singam Laxmi Chandana**

B.Tech – Computer Science and Engineering (AI & ML)


---

⭐ If you find this project useful, consider giving this repository a star!
