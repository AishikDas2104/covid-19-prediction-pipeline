# COVID-19 Detection from Cough Audio using Deep Learning

This project implements an end-to-end audio processing and deep learning pipeline
to predict COVID-19 status from cough audio recordings.

## Dataset
- Coswara Dataset (Heavy Cough Subset)
- Audio files are not included due to size and licensing constraints

## Methodology
- Audio preprocessing using Librosa
- Feature extraction using Mel spectrograms
- Deep learning models:
  - CNN
  - Lightweight CNN
  - Deep CNN
  - Simple RNN
- Model evaluation using accuracy and confusion matrix

## Files
- `covid19_prediction_pipeline.ipynb` — Jupyter Notebook (full pipeline)

## Results
CNN-based models outperform the RNN, highlighting the importance of spatial
feature learning for spectrogram-based audio classification.

## Author
Aishik Das
