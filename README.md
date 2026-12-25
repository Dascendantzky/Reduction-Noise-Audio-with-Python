# Audio Noise Reduction with Adaptive Filters

Comparing LMS, NLMS and RLS filters for removing noise from speech.

## Results
| Filter | MSE | SNR (dB) |
|---|---|---|
| LMS | 0.001755 | 7.68 |
| **NLMS** | **0.001632** | **7.99** |
| RLS | 0.006203 | 2.19 |

NLMS performed best with the parameters tested. The filters use the clean signal as reference, so this is a controlled experiment rather than blind denoising.

## Files
- `Perbandingan LMS, NLMS, RLS.ipynb`: comparison (update the input filenames to match your audio)
- `Reduksi Kebisingan NLMS.ipynb`: NLMS with spectrum analysis and band-pass filtering
- `bising.wav`, `bersih.wav`: noisy and clean input
- `*_filtered.wav`: outputs

**Stack:** Python, NumPy, SciPy, Matplotlib, pydub
