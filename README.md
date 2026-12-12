# 🤖 Fine-Tuning BERT for Question Answering using SQuAD

An **Extractive Question Answering (QA)** system built by fine-tuning a pre-trained BERT model (`bert-base-uncased`) on the SQuAD dataset using Hugging Face Transformers.

## 📌 Project Overview

Question Answering (QA) is an important Natural Language Processing (NLP) task that enables a model to identify relevant answers to questions from a given passage of text.

In this project, I fine-tuned a pre-trained **BERT (`bert-base-uncased`)** model on the **Stanford Question Answering Dataset (SQuAD)** to build an extractive Question Answering system.

The model learns to identify the start and end positions of an answer within a given context. The project covers the complete fine-tuning workflow, from dataset preparation and tokenization to model evaluation and custom question testing.

## 🎯 Project Objectives

- Understand the differences between Text Classification and Question Answering.
- Explore and prepare the SQuAD dataset.
- Tokenize question-context pairs using the BERT tokenizer.
- Fine-tune a pre-trained BERT model for extractive Question Answering.
- Evaluate model performance using Exact Match (EM) and F1 Score.
- Test the fine-tuned model using custom questions and contexts.

## 📊 Dataset

**Dataset:** [SQuAD – Stanford Question Answering Dataset](https://huggingface.co/datasets/rajpurkar/squad)

The dataset was loaded using the Hugging Face Datasets library.

| Split | Number of Examples |
|---|---:|
| Training | 87,599 |
| Validation | 10,570 |
| **Total** | **98,169** |

Each dataset example contains:

- **Context:** A passage containing relevant information.
- **Question:** A question based on the context.
- **Answer:** The expected answer and its character positions within the context.

## 🛠️ Technologies & Tools

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **NLP Model:** BERT (`bert-base-uncased`)
- **Model Training:** Hugging Face Transformers, Trainer API
- **Dataset Handling:** Hugging Face Datasets
- **Evaluation:** Evaluate
- **Numerical Computing:** NumPy
- **Development Environment:** Google Colab / Jupyter Notebook

## 🔄 Project Workflow

### 1. ⚙️ Environment Setup

Installed and imported the required libraries, including Transformers, Datasets, Evaluate, and PyTorch.

### 2. 📂 Dataset Loading & Exploration

Loaded the SQuAD dataset and explored training and validation samples to understand the dataset structure and answer annotations.

### 3. 🔤 Tokenization & Preprocessing

Used the `bert-base-uncased` tokenizer to process question-context pairs.

**Key preprocessing configurations:**

| Configuration | Value |
|---|---|
| Maximum Sequence Length | 384 |
| Stride | 128 |
| Context Truncation | `only_second` |
| Padding | `max_length` |

The preprocessing function also mapped the answer's character positions to the corresponding token-level start and end positions. This allows BERT to learn where the answer span begins and ends within the context.

### 4. 🧠 Model Setup

Loaded the pre-trained BERT model using Hugging Face's `AutoModelForQuestionAnswering`.

The model includes two output layers that predict:

- Start position of the answer.
- End position of the answer.

### 5. 🚀 Model Fine-Tuning

Fine-tuned BERT on the SQuAD training dataset using the Hugging Face Trainer API.

**Training configuration:**

| Parameter | Value |
|---|---:|
| Learning Rate | 3e-5 |
| Training Epochs | 2 |
| Training Batch Size | 8 |
| Evaluation Batch Size | 8 |
| Gradient Accumulation Steps | 2 |
| Weight Decay | 0.01 |
| Maximum Sequence Length | 384 |

After training, the fine-tuned model and tokenizer were saved locally for later use.

### 6. 📈 Model Evaluation

Evaluated the fine-tuned model on the SQuAD validation dataset using two standard Question Answering metrics.

**Evaluation results:**

| Evaluation Metric | Score |
|---|---:|
| Exact Match (EM) | **81.17%** |
| F1 Score | **88.37%** |

**Understanding the metrics:**

- **Exact Match (EM):** Measures the percentage of predictions that exactly match the reference answer after normalization.
- **F1 Score:** Measures the token-level overlap between the predicted answer and the reference answer, considering precision and recall.

The results show that the model achieved an 88.37% F1 Score and an 81.17% Exact Match score on the validation dataset.

### 7. 💬 Custom Question Answering Tests

Tested the fine-tuned model with custom questions and manually provided contexts to check its ability to extract relevant answers.

**Example 1:**

**Context:**
> Albert Einstein developed the theory of relativity in the early 20th century.

**Question:**
> Who developed the theory of relativity?

**Predicted Answer:** `Albert Einstein`

**Example 2:**

**Context:**
> The Eiffel Tower is located in Paris, France. It was completed in 1889 and became one of the most famous landmarks in the world.

**Question:**
> Where is the Eiffel Tower located?

**Predicted Answer:** `Paris, France`

Both examples successfully extracted the expected answers from their respective contexts.

## 🖼️ Project Infographic

The infographic below provides a visual overview of the BERT Question Answering project, including its workflow, model, dataset, and evaluation results.

![BERT Question Answering Project Infographic](results/bert_question_answering_example_infographic.png)

## 📁 Repository Structure

```text
bert-question-answering-squad/
│
├── results/
│   └── bert_question_answering_example_infographic.png
│
├── fine_tuning_bert_question_answering.ipynb
├── evaluation_results.json
├── requirements.txt
├── .gitignore
└── README.md
```

### 📄 File Descriptions

| File / Folder | Description |
|---|---|
| `images/` | Contains the project infographic. |
| `fine_tuning_bert_question_answering.ipynb` | Notebook containing dataset preparation, tokenization, fine-tuning, evaluation, and custom testing. |
| `evaluation_results.json` | Stores the model evaluation results. |
| `requirements.txt` | Lists the project dependencies. |
| `.gitignore` | Specifies files and folders Git should ignore. |
| `README.md` | Project documentation. |

## 📚 Key Learnings

Through this project, I gained practical experience with:

- Understanding Transformer architecture and pre-trained language models.
- Processing question-context pairs using BERT tokenization.
- Mapping answer character positions to token start and end positions.
- Fine-tuning BERT using the Hugging Face Trainer API.
- Evaluating Question Answering models using Exact Match and F1 Score.
- Building and testing an extractive Question Answering system.

## 🏁 Conclusion

This project gave me hands-on experience with fine-tuning a pre-trained Transformer model for a specific NLP task.

By working with BERT and the SQuAD dataset, I explored the complete Question Answering pipeline, including data preprocessing, tokenization, model fine-tuning, evaluation, and custom inference.

It was a valuable learning experience that strengthened my understanding of **Natural Language Processing, Deep Learning, and Transformer-based Question Answering systems.**

---

### 📝 Project Information

- **Project Type:** Natural Language Processing | Transformer Fine-Tuning | Question Answering
- **Model:** BERT (`bert-base-uncased`)
- **Dataset:** SQuAD
- **Framework:** PyTorch & Hugging Face Transformers
- **Evaluation Metrics:** Exact Match (EM) & F1 Score
