### [JobPostHighlights: Hybrid AI & System One Scoring](https://github.com/hellosaumil/JobPostHighlightsExtension)
#### Sep 2026

- Built a `Chrome sidebar extension` evaluating job fit via `extraction & decision stages` using `Prompt API` (Gemini Nano), `Ollama`, cloud `Gemini` models.

- Scored extracted facts on a `0–5 rubric` via `System One` family of `decision models` (`gemini-decision-1`, `tev1:0.8b`) in one pass at `~0 output tokens`.

---
### [Agricultural Terrains Image Classification on Satellite Imagery](https://github.com/hellosaumil/deepsat-aws-emr-pyspark)
#### May 2019

- Deployed a distributed `PySpark` `Random Forest` pipeline on `AWS EMR` and `S3`, classifying `405K` `[DeepSat](https://www.kaggle.com/crawford/deepsat-sat6)` images into `6 terrains` at `92% accuracy`.
- Cut training time `~85%` via `PCA` at `<$0.20/run` on `m5.xlarge` clusters; one codebase runs local or cloud, scoring `81K` samples in `<5 min`.

---
### [Deep Speech Recognition: Phonemes and Digits](https://drive.google.com/drive/folders/1C59f-HTYvSWZ5iUEIMvxXTJogwpAaULU?usp=sharing)
#### Dec 2018

- Built an end-to-end `RNN` pipeline in `TensorFlow`/`Keras` on `[TIMIT](https://catalog.ldc.upenn.edu/LDC93S1)` and `[TIDIGITS](https://catalog.ldc.upenn.edu/LDC93S10)` spectrograms, with a custom padded batch generator and `Masking`.
- Scaled training on `AWS EC2` from `2.75 hrs` to `~45s` per epoch; grid search tuned a `2-layer LSTM` to `~64% accuracy` under `Stratified K-Fold`.
