---
noteId: "29db0220e96a11f1a202f51bea3f43fd"
tags: []

---

# Fongbe ASR project structure

This repository currently contains the competition data and its official utilities, plus the provided starter notebook. The model-training and inference pipeline has not been implemented yet, so pipeline module names are not created as empty files.

```text
fongbe-asr/
├── notebooks/
│   └── starter_notebook.ipynb
├── src/
│   ├── normalize.py
│   ├── score.py
│   ├── syllabify.py
│   └── measure_frugality.py
├── tests/
│   └── test_score.py
├── data/                         # local only; ignored by Git
│   ├── Train_reliable.csv
│   ├── Train_uncertain.csv
│   ├── Train_religious.csv
│   ├── Test.csv
│   ├── SampleSubmission.csv
│   └── audio/                     # extracted audio; ignored by Git
├── requirements.txt
├── .gitignore
├── README.md                      # original competition dataset README
├── conventions.md                # competition transcription and resource rules
└── fullprojet.txt                 # organized competition brief
```

## Why this structure

- `normalize.py`, `syllabify.py`, `score.py` and `measure_frugality.py` are utilities supplied for the competition. The authoritative working copies live in `src/`; compatibility copies in `data/` let the provided notebook work with its original paths. Keep the copies synchronized when changing an official tool.
- `test_score.py` belongs in `tests/`, alongside future tests. It tests the official scoring implementation and needs `rapidfuzz`.
- `starter_notebook.ipynb` is the only current training workflow. It is in `notebooks/`; use it as the source when implementing reusable pipeline code.
- Keep large competition CSVs and extracted audio under `data/` locally, but out of version control. The challenge rules prohibit redistribution.
- Add `dataset.py`, `preprocessing.py`, `model.py`, `train.py`, `evaluate.py`, `inference.py` and `quantize.py` when each module has a concrete implementation. `evaluate.py` should call the official `score.py`; `inference.py` should produce plain transcription CSVs and a separate submission step should call `syllabify.py`.

## Suggested implementation order

1. `dataset.py` and `preprocessing.py`: load CSV metadata, resolve audio paths and build consistent train/validation examples.
2. `model.py` and `train.py`: define the model and reproducible training loop, starting from the provided notebook.
3. `evaluate.py`: evaluate plain transcriptions with the official scoring tools and the recommended held-out speakers.
4. `inference.py`: generate `id, transcription` predictions on CPU.
5. `quantize.py`: export/quantize the trained model and measure the final system with `measure_frugality.py`.

Install local scoring dependencies with `python -m pip install -r requirements.txt`. Run the scoring checks from the project root with `python tests/test_score.py`.

