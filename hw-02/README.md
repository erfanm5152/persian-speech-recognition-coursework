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

### Recorded word error rates

| Model | Greedy WER | Best archived beam WER | Best beam width |
| --- | ---: | ---: | ---: |
| QuartzNet | 37.02% | 36.77% | 50 |
| Conformer-CTC | 35.79% | 35.35% | 10 |

These values come from the saved test output. Conformer-CTC has the lower error rate in both comparisons. For each model, the best tested beam is reported independently.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, NeMo and the notebook's decoding tools. Obtain the authorized course corpus and preserve the prescribed split.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
