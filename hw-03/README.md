# Frozen encoder and fine-tuned wav2vec 2.0

## Problem

Measure the impact of freezing or updating the pretrained encoder on Persian recognition.

## Approach

Normalize text and prepare a character vocabulary and padded CTC batches. Train the frozen-encoder and full fine-tuning stages, then evaluate greedy and beam search configurations with sample transcripts.

```mermaid
flowchart LR
    A["Prepare waveforms and transcripts"]
    B["Train frozen or fully fine-tuned model"]
    C["Apply greedy or beam decoding"]
    D["Compare WER and example errors"]
    A --> B --> C --> D
```

### Experimental design

The frozen stage trains the output side while keeping the pretrained acoustic representation fixed. Full fine-tuning can adapt those acoustic features to the course data. Compare greedy to greedy before attributing a difference to fine-tuning. The beam experiments measure a separate decoder change.

## Results and examples

Compare WER across training phases and decoding methods separately, using the same held-out references and text normalization.

### Recorded word error rates

| Training phase | Greedy WER |
| --- | ---: |
| Frozen encoder | 32.79% |
| Full fine-tuning | 17.44% |

The relative reduction in the recorded greedy word error rate is about 47% on this split. The separate beam-search and language-model experiments are available in the submitted notebook.

### Reading the change in WER

![Recorded greedy word error rate falls from 32.79 percent with a frozen encoder to 17.44 percent with full fine-tuning](greedy-word-error-rate.png)

On the reported split, the difference is 15.35 percentage points with greedy decoding fixed. Word error rate divides substitutions, deletions and insertions by the number of reference words after the chosen normalization. For an invented four-word reference, one substituted word and one deleted word yield 2 ÷ 4 = 50% WER. The notebook includes decoding experiments that require their own comparison under matched training and text normalization settings.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, Hugging Face transformers and datasets, audio libraries and PyCTCDecode. The large course speech corpus and trained models are external inputs.

## Data access

The evaluation uses the Amirkabir course corpus. CTC training uses a character vocabulary generated in the notebook. Keep the same reference normalization, vocabulary and data split to compare results.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)

### Synthetic transcript comparison

For the invented Persian reference «کتاب روی میز است» and prediction «دفتر روی میز», one substitution and one deletion give 2/4 = 50% WER. Use the same text normalization for references and predictions before computing WER. The aggregate WER values above came from the coursework experiments.
