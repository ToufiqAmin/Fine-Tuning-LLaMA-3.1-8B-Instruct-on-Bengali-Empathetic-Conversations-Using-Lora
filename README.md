# Fine-Tuning LLaMA 3.1-8B-Instruct on Bengali Empathetic Conversations

## 📌 Project Overview
This project fine-tunes **LLaMA 3.1-8B-Instruct** on a custom dataset of **Bengali empathetic conversations** using **parameter-efficient fine-tuning (LoRA/Unsloth)**.  
The goal is to build a model capable of generating empathetic, culturally-aware responses in Bengali while maintaining full sequence length.

Key highlights:
- LoRA applied to attention layers for efficient training
- Full-sequence tokenization (no truncation of context length)
- Training on free GPU environments (Kaggle)
- Evaluation with both **automatic metrics** and **human judgment**

---

## ⚙️ Requirements

### Functional
- Preprocess dataset for LLM fine-tuning
- Fine-tune LLaMA 3.1-8B-Instruct using LoRA/Unsloth
- Evaluate using:
  - **Perplexity**
  - **BLEU**
  - **ROUGE**
  - Human evaluation (empathetic response quality)
- Store logs:
  - **LLAMAExperiments**: id, model_name, lora_config, train_loss, val_loss, metrics, timestamp
  - **GeneratedResponses**: id, experiment_id, input_text, response_text, timestamp

### Core Design
- **Classes**: `LLAMAFineTuner`, `DatasetProcessor`, `Evaluator`
- **Algorithm**:
  - LoRA adaptation for attention layers
  - Evaluation pipeline for metrics + human testing
- **Design Pattern**: Strategy pattern for choosing LoRA or Unsloth
- **Resource Optimization**: Gradient checkpointing, mixed precision training

---

## 🛠️ Non-Functional Requirements
- Efficient use of Kaggle free GPU environment
- Logging and checkpointing for reproducibility
- Modular code for swapping datasets, LoRA configs, and evaluation metrics

---

## 📂 Deliverables
- Scripts/notebooks for:
  - Preprocessing
  - LoRA/Unsloth fine-tuning
  - Evaluation
- Sample model responses on test prompts
- Evaluation metrics table and analysis
- Documentation of:
  - LoRA/Unsloth configuration
  - Training strategy
  - Challenges faced

---

## 🚀 Training Logs (Sample)
Step    Training Loss 10      1.6276 20      1.3073 30      0.7526 40      0.2367 50      0.1480 ... 200     0.0289 220     0.0291

---

## ⚡ Challenges Faced
- PyTorch library mismatches (CPU vs GPU builds)
- BF16 → INT → LONG conversion issues
- Version incompatibilities across dependencies
- Kernel restarts required for stable environment setup

---

## 📊 Evaluation
- **Automatic Metrics**: Perplexity, BLEU, ROUGE
- **Human Evaluation**: Empathy, relevance, fluency, safety
- **Logging**: Structured experiment tracking with reproducibility

---

## 🔒 Security Notes
- Hugging Face tokens are managed via environment variables (`HF_TOKEN`)
- Sensitive files are excluded via `.gitignore`
- Large model files tracked with **Git LFS**

---

## 📜 License
This project is released under the MIT License. See [LICENSE](LICENSE) for details.

---

## 🙌 Acknowledgements
- Hugging Face Transformers & PEFT
- Kaggle GPU resources
- Bengali Empathetic Conversations dataset

