# 🩺 Medical AI Chatbot

This project is an AI-powered medical chatbot built using large language models and fine-tuning techniques.  
It is designed to answer basic medical questions and provide informative responses using a custom-trained model.

---

## 📌 Features
- Medical question answering
- Fine-tuned LLaMA2-based language model
- LoRA-based parameter-efficient training
- 4-bit quantization for memory efficiency
- Command-line chat interface
- Experiment tracking with Weights & Biases

---

## 🛠️ Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- PEFT (LoRA)
- BitsAndBytes
- Weights & Biases
- Google Colab (for training)

---

## 📊 Dataset
This project uses the following medical dataset from Hugging Face:

- aboonaji/wiki_medical_terms_llam2_format

The dataset is downloaded automatically when the training script is executed.

---

## 🤖 Base Model
The chatbot is fine-tuned using the following pretrained model:

- aboonaji/llama2finetune-v2

---

## 📁 Project Structure

