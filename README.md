# El Niño Viracnon–Caramoranon Translation Project

A Google Colab-based project for low-resource Bikol dialect translation related to the El Niño environmental topic. The uploaded notebook contains data preparation, model fine-tuning with PEFT/LoRA, translation, and evaluation workflows.

## Project contents

```text
ElNino_Viracnon_Caramoranon_Repository/
├── ElNino_Translation_Project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## Main technologies

- Python and Google Colab
- Hugging Face Transformers and Datasets
- PyTorch
- PEFT (LoRA)
- SentencePiece
- SacreBLEU (BLEU, chrF++, TER)
- Pandas, NumPy, Matplotlib

## Getting started

1. Create a new repository on GitHub.
2. Upload this repository's files.
3. Open `ElNino_Translation_Project.ipynb` in Google Colab.
4. Upload the required dataset files when prompted by the notebook.
5. Run the notebook cells in order, using a GPU runtime for model fine-tuning where available.

## Dataset

Place the prepared dataset files in the `data/` directory or upload them directly to the Colab session, depending on the notebook cell paths. Expected CSV files in parts of the notebook include:

- `train.csv`
- `validation.csv`
- `test.csv`

The notebook also refers to an Excel source dataset. Check the column names expected by the relevant cells before running.

**Important:** Do not commit private, personally identifiable, or restricted dataset records. Add only data that you have permission to share. Large datasets and trained model weights are better stored separately (for example, in Google Drive or an approved model/data repository).

## Evaluation outputs

Depending on which notebook sections are successfully run, outputs may include:

- Training history
- Translation predictions
- BLEU, chrF++, and TER scores
- Average translation latency
- Linguistic error-analysis table
- Final Excel evaluation report

## Reproducibility note

The uploaded notebook contains multiple model configurations and workflow sections (including mT5 and NLLB/LoRA references). Review the model and dataset configuration cells and make them consistent before treating the notebook as a final reproducible pipeline. Run all cells from a fresh Colab runtime to verify the workflow.

## Citation

If you use this project in academic work, cite the project repository after publishing it on GitHub and cite the underlying pretrained model(s), datasets, and software libraries as appropriate.
