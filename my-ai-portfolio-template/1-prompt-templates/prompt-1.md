# Prompt 02: <short title>

**Task:** Text Summarization

## Weak prompt (before)
```
Summarize the below - <content in transformer architecture : source - wikipedia>

```

## Improved prompt (after)
```
Summarize the text below

CONSTRAINS :
 - Maximum of 80 words
 - Exactly 3 bullet points
 - Include technical Jargons
 - Do not add facts or citations that are not in text

TONE : EXPLAIN IN A FORMAL MANNER

Text : In deep learning, the transformer is a family of artificial neural network architectures based on the multi-head attention mechanism, in which input data such as text, images, or audio is converted to a sequence of numerical representations called tokens, and each token is converted into a vector through an embedding layer. At each layer, each token is then contextualized within the scope of the context window with other (unmasked) tokens via a parallel multi-head attention mechanism, allowing the signal for key tokens to be amplified and less important tokens to be diminished. Because self-attention is permutation-equivariant, transformers typically add static or learned positional encodings to capture token order. Causal masking also provides an implicit positional signal. Because transformers do not process tokens one at a time, their computations can be parallelized across sequence positions during training more readily than those of recurrent neural networks like long short-term memory (LSTM). Later variations have been widely adopted for training large language models (LLMs) on large (language) datasets.[citation needed ] The original version of the transformer architecture was proposed in the 2017 paper "Attention Is All You Need" by researchers at Google. The predecessors of transformers were developed as an improvement over previous architectures for machine translation, but have found many applications since. They are used in large-scale natural language processing, computer vision (vision transformers), reinforcement learning, audio, multimodal learning, robotics, and playing chess. It has also led to the development of pre-trained systems, such as generative pre-trained transformers (GPTs).

```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 5 | 2 | 4 | 5 |
| ChatGPT | after | 5 | 5 | 5 | 5 |
| Gemini | before | 5 | 2 | 3 | 5 |
| Gemini | after | 5 | 5 | 5 | 5 |
| Claude | before | 5 | 4 | 4 | 5 |
| Claude | after | 5 | 5 | 5 | 5 |
| Copilot | before | 5 | 2 | 3 | 5 |
| Copilot | after | 5 | 5 | 5 | 5 |

## Failure observed

## Change made

## Result after change
Improved / No change / Worse

## Honest conclusion
