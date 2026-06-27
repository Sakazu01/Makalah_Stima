# SADP Experiment

Eksperimen untuk makalah IF2211 Strategi Algoritma (ITB):
**"Segment-Aware Dynamic Programming for Automatic Subtitle Reconstruction from ASR Transcription Errors"**

## Cara menjalankan (end-to-end)

Jalankan semua sel di `SADP_Experiment.ipynb` dari atas ke bawah secara berurutan.

Tidak perlu install tambahan selain `matplotlib`, `numpy`, dan `nltk` (sudah terinstall).

## Hasil utama

SADP vs Needleman-Wunsch baseline pada Reuters corpus (400 kalimat, 58 passage, Phi_cross=-20):

### Eksperimen A — Perbandingan Utama

| Noise | SADP WAA | NW WAA | SADP WER | NW WER | SADP F1 | NW F1 |
|-------|----------|--------|----------|--------|---------|-------|
| 10%  | **0.5618** | 0.5551 | **0.5913** | 0.5965 | 0.8291 | **0.8303** |
| 20%  | **0.5604** | 0.5545 | **0.6491** | 0.6524 | 0.8272 | **0.8303** |
| 35%  | **0.5536** | 0.5519 | **0.7238** | 0.7249 | 0.8238 | **0.8303** |

SADP unggul WAA dan WER di semua level noise. Boundary F1 NW sedikit lebih tinggi karena NW tidak memberi penalti saat melintasi batas.

### Eksperimen B — Ablation Study (noise=20%)

| Skenario | SADP WAA | NW WAA | SADP WER | NW WER |
|----------|----------|--------|----------|--------|
| Control (kedua sinyal) | **0.5564** | 0.5518 | **0.6517** | 0.6559 |
| punct_missing | 0.5522 | **0.5540** | 0.6600 | **0.6531** |
| pause_missing | **0.5567** | 0.5526 | 0.6742 | 0.6568 |

SADP kehilangan keunggulan saat sinyal tanda baca hilang (`punct_missing`), tetap unggul saat sinyal akustik hilang (`pause_missing`).

### Eksperimen C — Synthetic Boundary-Overlap Corpus

| Noise | SADP WAA_x | NW WAA_x | WAA_x Gain |
|-------|------------|----------|------------|
| 10%  | **1.0000** | 0.9157 | +0.0843 |
| 20%  | **0.9917** | 0.7909 | +0.2008 |
| 35%  | **0.9537** | 0.6919 | +0.2618 |

WAA_x = akurasi khusus untuk kata shared-boundary (ambiguitas maksimum). SADP jauh lebih unggul di sini.
