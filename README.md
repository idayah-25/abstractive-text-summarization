# abstractive-text-summarization
AI model for abstractive text summarization using BART

Objective:
The goal of Phase 2 was to fine-tune a pre-trained transformer model (BART) for the task of abstractive text summarization. Using transfer learning, the model was trained on the CNN/DailyMail dataset to generate high-quality summaries from news articles.

1. Transfer Learning

Instead of training from scratch, the pre-trained BART model (facebook/bart-large-cnn) developed by Facebook AI was used.

Transfer learning allows the model to leverage previously learned language patterns, reducing training time and improving performance.

Fine-tuning adapts the model specifically to the summarization task using your dataset.

2. Dataset and Preprocessing

Dataset: CNN/DailyMail (subset for Colab: 2,000 training examples, 500 validation examples).

Tokenization:

Articles tokenized as input_ids (max length 512)

Highlights tokenized as labels (max length 128)

Formatting: Converted to PyTorch tensors (input_ids, attention_mask, labels) ready for training.

3. Training Setup

Framework: Hugging Face Transformers with PyTorch

Trainer Initialization:

Model: BartForConditionalGeneration

TrainingArguments:

Learning rate: 3e-5

Batch size: 4

Epochs: 1

Weight decay: 0.01

Logging every 100 steps

GPU used for faster training

Trainer handles: training, evaluation, and saving best checkpoints.

4. Model Fine-Tuning

Training executed on the preprocessed dataset.

Validation performed at the end of each epoch.

Loss decreased steadily, indicating the model was learning to generate summaries.

5. Evaluation

Validation loss used as primary metric during training.

Sample summaries generated from test articles confirmed the model could produce coherent and context-aware summaries.

Optional: ROUGE scores can be calculated to measure similarity to reference summaries.

6. Model Saving

The fine-tuned model was saved for reuse and deployment:

fine_tuned_bart/
├── config.json
├── pytorch_model.bin
├── tokenizer_config.json
├── vocab.json
└── merges.txt

This ensures the model can be loaded later for evaluation or deployment without retraining.

Outcome

By the end of Phase 2:

The BART model was successfully fine-tuned on the summarization dataset.

It can generate abstractive summaries that are coherent and contextually accurate.

The model is saved and ready for the next phase (evaluation or deployment).
