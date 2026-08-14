# Training Format Notes

## Dataset

Source files:
- train_v3.jsonl
- eval_v3.jsonl

These files were used without manual editing.

## Training Template

Input:
instruct: <instruction>

Output:
<output>

## Example

Input:
instruct: What is RAM?

Output:
RAM is temporary memory used by a computer.

## Tokenization

- Tokenizer: google/flan-t5-small
- Maximum sequence length: 256 tokens
- Examples longer than 256 tokens are flagged for review.
