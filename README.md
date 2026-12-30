# EEG-Based Seizure Prediction

Capstone project 26-2-R-7 · Software Engineering, Braude College of Engineering
Ibrahim Asad · Safa Awad · Advisor: Dr. Samah Idrees Ghazawi

## What this project is

We tested whether a small, explainable score computed from EEG can warn of an epileptic seizure a few minutes before it starts.

The score, **Ψ (Psi)**, follows the Complexity Collapse hypothesis: a seizure is the brain becoming simpler and more synchronized. Every 5 seconds, Ψ combines three features:

| Feature | Measures |
|---|---|
| Multiscale Lempel–Ziv complexity (MLZC) | How varied the signal is |
| Phase-locking value (PLV) | How synchronized the channels are |
| Persistent homology | The shape of the channel network |

MLZC and PLV are computed from 0/1 versions of the signal, to keep them light. Each window is compared with the same patient's own recent normal EEG, and an alarm needs several minutes of unusual scores.

## Main result

**Ψ does not predict seizures better than random alarms.** We tested it on patients it had not learned from (leave-one-subject-out, 22 folds).

| Question | Result |
|---|---|
| Does Ψ predict seizures, at about 0.15 false alarms per hour? | 3 of 125 (signed version) and 4 of 125 (absolute version); random alarms catch about 2 % |
| Do other settings help? | No: none of 194 comparisons is better than chance after correction |
| Does Ψ react during seizures? | Weakly, in some patients: 16 of 152 seizures at 0.5 false alarms per hour, against about 1 by chance |
| Could our evaluation find a real signal? | Yes: 54 % of seizures are caught when a shift of 2 standard deviations is added |
| Is it lighter? | The stored 0/1 data is 48 times smaller; the whole computation is about 1.4 times faster on a PC processor |

This is a research result, not a medical device.

## What is in this repository

```
├── README.md
├── Phase A/          Phase A book and slides
└── Phase B/
    ├── Phase_B_book.pdf
    ├── poster.pdf
    ├── notebooks/    The four Colab notebooks
    └── results/      Result tables (CSV) and figures
```

### Phase A: research and design

| File | Contents |
|---|---|
| [Phase A book](<Phase A/Capstone Project _ PhaseA_26-2-R-7 6.pdf>) | Background, method and plan (PDF) |
| [Phase A slides](<Phase A/Seizure_Prediction_PhaseA_Ibrahim_Assad_Safa_Awad.pptx>) | Presentation (PPTX) |

### Phase B: implementation and evaluation

| Path | Contents |
|---|---|
| [Phase B book](<Phase B/Phase_B_book.pdf>) | Full method, results and discussion (PDF) |
| [Poster](<Phase B/poster.pdf>) | One-page summary of the project (PDF) |
| [`notebooks/seizure_pipeline.ipynb`](<Phase B/notebooks/seizure_pipeline.ipynb>) | **Main notebook**: raw EEG to final evaluation. Start here |
| [`notebooks/phase_a_deliverables.ipynb`](<Phase B/notebooks/phase_a_deliverables.ipynb>) | Running time, memory and the ten Phase A checkpoints |
| [`notebooks/seizure_experiments.ipynb`](<Phase B/notebooks/seizure_experiments.ipynb>) | The evaluation repeated with one setting changed at a time, plus two added analyses |
| [`notebooks/extra_checks.ipynb`](<Phase B/notebooks/extra_checks.ipynb>) | Shuffle test, tuning on test data, a filter that uses only past samples, personal alert check |
| [`results/`](<Phase B/results>) | The result tables (CSV) and figures the notebooks produced |

The notebooks include their outputs, so the results can be read on GitHub without running anything.

## How to run it

The notebooks run in Google Colab with Google Drive.

1. Download the [CHB-MIT Scalp EEG Database v1.0.0](https://physionet.org/content/chbmit/1.0.0/) (about 40 GB) to `MyDrive/chbmit/`. In Colab, with Drive mounted:
   ```
   !pip install -q awscli
   !aws s3 sync --no-sign-request s3://physionet-open/chbmit/1.0.0/ /content/drive/MyDrive/chbmit
   ```
2. Open `Phase B/notebooks/seizure_pipeline.ipynb` in Colab and choose **Runtime → Run all**. The first run takes several hours. Finished files are saved, so it continues after a disconnect.
3. Run the other three notebooks in `Phase B/notebooks/` in any order. They read the main notebook's outputs and never change them.

Outputs are written to `MyDrive/eeg_project/`. To check a run, expect 664 recordings, 182 seizures, 671,928 analysed windows and 125 evaluable seizures.

**Built with:** Python, NumPy, SciPy, pandas, scikit-learn, Numba, ripser, Matplotlib.

## Data

We use 23 cases from 22 subjects (chb01–chb23) of CHB-MIT, by Boston Children's Hospital and MIT, published on PhysioNet under the Open Data Commons Attribution License v1.0. The recordings are not included here.

- Shoeb, A. H. (2009). *Application of machine learning to epileptic seizure onset detection and treatment.* PhD thesis, MIT.
- Goldberger, A. L., et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*, 101(23), e215–e220.
