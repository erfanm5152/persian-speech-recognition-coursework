# QuartzNet and Conformer-CTC for Persian ASR

## Problem

Transcribe Persian audio with two end-to-end acoustic architectures and compare decoding choices.

## Approach

Prepare segmented utterances and train QuartzNet and Conformer-CTC. Produce transcripts with greedy and beam decoding, then compute word error rate on the recorded test split.

```mermaid
flowchart LR
    A["Prepare labeled speech segments"]
    B["Train each acoustic model"]
    C["Decode greedily or with beam search"]
    D["Score WER on held-out speech"]
    A --> B --> C --> D
```

## Results and examples

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, NeMo and the notebook's decoding tools. Obtain the authorized course corpus and preserve the prescribed split.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
