# Persian Automatic Speech Recognition Coursework

Two experiments on acoustic models and decoding for Persian automatic speech recognition. Graduate coursework at Amirkabir University of Technology.

| Submission | Scope |
| --- | --- |
| [QuartzNet and Conformer-CTC for Persian ASR](hw-02/) | Transcribe Persian audio with two end-to-end acoustic architectures and compare decoding choices. |
| [Frozen encoder and fine-tuned wav2vec 2.0](hw-03/) | Measure the impact of freezing or updating the pretrained encoder on Persian recognition. |

The notebooks contain the coursework source and start with cleared outputs. Supply the original inputs from your authorized local copy or the linked public sources. The examples here use invented inputs or aggregate evaluation results.

## Compare like with like

[Homework 2](hw-02/) compares CTC recognizers and decoders. [Homework 3](hw-03/README.md#reading-the-change-in-wer) holds greedy decoding fixed to isolate the reported difference between frozen and fully fine-tuned encoders.

## Dataset links

- [Exercise 02 data and access notes](hw-02/README.md#data-access)
- [Exercise 03 data and access notes](hw-03/README.md#data-access)

[Synthetic transcript comparison](hw-03/README.md#synthetic-transcript-comparison).
