# Embeddings Lab - AREp

This repository contains a Jupyter notebook that follows Chapter 2 of "Build a Large Language Model (From Scratch)" by Sebastian Raschka.

## Files

- `embeddings.ipynb`: Main notebook with code, explanations, and experiment.
- `the-verdict.txt`: Public domain short story used as input text.

## Notebook Overview

1. **Install packages**: Installs torch and tiktoken if needed.
2. **Import libraries**: Loads torch and tiktoken, checks versions.
3. **Load text**: Reads the story from `the-verdict.txt`.
4. **Tokenize**: Converts text to tokens using GPT-2's BPE tokenizer.
5. **Dataset**: Slices tokens into overlapping chunks for training.
6. **Experiment**: Changes max_length and stride to show sample counts and overlap.
7. **Embeddings**: Converts token IDs to dense vectors for neural network input.
8. **Explanations**: Markdown cells explain each step and answer key questions about embeddings.

## How to Run

1. Open `embeddings.ipynb` in Jupyter or VS Code.
2. Run all cells sequentially.
3. Review outputs and explanations.

## Grading Criteria

- Notebook runs cleanly with outputs.
- Clear personal explanations for each step.
- Experiment and understanding of overlap.

## Author

Juan Sebastian Buitrago Piñeros
