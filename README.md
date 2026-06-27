# SADP Experiment

Eksperimen untuk makalah IF2211 Strategi Algoritma (ITB):
**"Segment-Aware Dynamic Programming for Automatic Subtitle Reconstruction from ASR Transcription Errors"**

## Cara menjalankan (end-to-end)

```bash
cd sadp-experiment
python src/run_experiment.py   # generate data + jalankan eksperimen (~30 detik)
python src/visualize.py        # buat figures PNG
```

Tidak perlu install tambahan selain `matplotlib`, `numpy`, dan `nltk` (sudah terinstall).

## Hasil utama

SADP vs Needleman-Wunsch baseline pada Reuters corpus (200 kalimat, 42 passage):

| Noise | SADP WAA | NW WAA | SADP WER | NW WER |
|-------|----------|--------|----------|--------|
| 10%  | **0.5669** | 0.5578 | **0.5621** | 0.5749 |
| 20%  | **0.5665** | 0.5572 | **0.6224** | 0.6350 |
| 35%  | **0.5662** | 0.5581 | **0.6983** | 0.7033 |

Lihat `results/summary_report.md` untuk interpretasi lengkap.
