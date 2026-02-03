# 🧠 Transformer-Based Text Summarization

This project implements an **automated text summarization system** using **pre-trained transformer models** from Hugging Face. It generates concise summaries from long input text and compares the performance of multiple models.

---

## 📌 Project Overview

Text summarization is an important task in **Natural Language Processing (NLP)**. This project focuses on **abstractive text summarization**, where the model generates new sentences that capture the core meaning of the original text.

The project uses three powerful transformer-based models:
- **BART**
- **T5**
- **PEGASUS (XSUM)**

Each model summarizes the same input text, allowing comparison based on fluency, length, and information coverage.

---

## 🛠️ Models Used

| Model | Description |
|------|------------|
| BART (`facebook/bart-large-cnn`) | Produces fluent and well-structured summaries |
| T5 (`t5-small`) | Uses a text-to-text approach for summarization |
| PEGASUS (`google/pegasus-xsum`) | Designed specifically for abstractive summarization |

---

## ⚙️ Tech Stack

- Python  
- Hugging Face Transformers  
- PyTorch  
- Google Colab / Jupyter Notebook  

---

## 🔄 Workflow

1. Load pre-trained model and tokenizer  
2. Provide input text  
3. Tokenize text with model-specific tokenizer  
4. Generate summary using beam search  
5. Decode and display summarized text  
6. Compare outputs across different models  

---

## ▶️ How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/Hitanshu480/text-summarization-transformers.git
Navigate to the project folder:

bash
Copy code
cd text-summarization-transformers
Install required libraries:

bash
Copy code
pip install transformers torch
Open the notebook:

Run Deep_Learning_Models_for_Automated_Text_Summarization.ipynb in Jupyter or Google Colab

📊 Key Learnings
Understanding differences between transformer architectures

Working with pre-trained NLP models

Handling model-specific input formats

Comparing summarization quality across models

🚀 Future Improvements
Add ROUGE/BLEU score evaluation

Build a Streamlit web application

Support file input (PDF/TXT)

Add GPU optimization

👤 Author
Hitanshu Sekhar Das
MCA | Data Analytics & NLP Enthusiast

🔗 GitHub: https://github.com/Hitanshu480
