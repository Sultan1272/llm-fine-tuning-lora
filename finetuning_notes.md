# Fine-Tuning Notes (Day 1)

## What is LoRA?

LoRA (Low-Rank Adaptation) is a parameter-efficient fine-tuning method.
Instead of updating every parameter of a model, it trains only small adapter layers while keeping the original model unchanged. This reduces memory usage and training time.

---

## Full Fine-Tuning vs LoRA

### Full Fine-Tuning
. Updates all model parameters.
. Requires more GPU memory.
. Slower and more expensive.
. Produces a full new model.

### LoRA
. Updates only adapter layers.
. Uses much less GPU memory.
. Faster and cheaper.
. Saves only small adapter weights.

---

## Why Use a Tiny Model First?


1. Downloads quickly.
2. Trains faster.
3. Works well on free Google Colab GPUs.

---

## What Could Go Wrong?

.  Poor-quality dataset leads to poor results.
. Too little training may not improve the model.
. Too much training can cause overfitting.
. Incorrect data formatting can cause training to fail.
. Running out of GPU memory if the model is too large.

---