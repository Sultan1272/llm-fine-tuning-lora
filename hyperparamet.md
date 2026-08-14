content = """# Hyperparameters

| Parameter | Value | Reason |
|-----------|-------|--------|
| Model  | google/flan-t5-small | Small model suitable for learning and experiments. |
| LoRA Rank (r) | 8 | Uses less memory while learning effectively. |
| LoRA Alpha | 32 | Balanced scaling for LoRA updates. |
| LoRA Dropout | 0.1 | Helps reduce overfitting. |
| Target Modules | q, v | Standard attention modules for T5 models. |
| Epochs | 3 | Good starting point for a small dataset. |
| Learning Rate | 5e-4 | Common learning rate for LoRA fine-tuning. |
| Batch Size | 4 | Fits comfortably on a Tesla T4 GPU. |
| Dry Run Dataset | 5 examples | Tests the training pipeline before full training. |
"""

with open("hyperparameters.md", "w") as f:
    f.write(content)

print("hyperparameters.md created successfully!")