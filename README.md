# Bangla TTS Local CPU Benchmark (Solutions 1–7)

Local CPU-only benchmark of 7 open-weight Bangla (Bengali) text-to-speech solutions, each installed in its own isolated `.venv` (or native C++/ggml build) on:

- **CPU:** 4 vCPU Intel(R) Xeon(R) CPU @ 2.00 GHz (`x86_64`, AVX2 / AVX-512)
- **RAM:** 15 GiB (+ 8 GiB swap)
- **GPU:** None (CPU-only)
- **OS:** Ubuntu 24.04 (Python 3.12.16)

## Test Script

> দাদুর সামনে মিতু গরম ইলিশ রাখতেই, জানালায় উঁকি দিল ভুতু। এক লাফে মাছ ছিনিয়েই সে ছুটল বৃষ্টিভেজা গলিতে! রাফি আটকাতে গিয়ে পিছলে পড়তেই, ভুতু চড়ে বসল দেয়ালে। তার সেই আয়েশি ভোজ দেখে হেসে উঠল রাফি, মিতু আর দাদু।

## Comparison Table

| # | Solution | Backend (CPU) | Model Size | `.venv` / Binary Size | Load Time | Generation Time | Audio Duration | RTF (Gen/Audio) | Sample Rate | Output Folder |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | **Indic-Tiny-TTS Bengali** (`sulabhkatiyar/indic-tiny-tts-bengali`) | ONNX Runtime (CPU) | 87 MB (ONNX; 99 MB repo) | 195 MB | 2.01 s | 3.23 s (F) / 2.82 s (M) | 17.30 s (F) / 16.29 s (M) | **0.187** (F) / **0.173** (M) | 24 kHz | [`01-indic-tiny-tts-bengali/`](01-indic-tiny-tts-bengali/) |
| 2 | **VoXtream3** (`herimor/voxtream3`) | `llama.cpp` (GGUF `q8_0`, CPU) | 1.0 GB (639 MB + 367 MB Mimi) | 8.7 GB (default pip CUDA wheels) | 13.39 s | 16.11 s (first frame 2.41 s) | 18.00 s | **0.895** | 24 kHz | [`02-voxtream3/`](02-voxtream3/) |
| 3 | **ZONOS3-Mini** (`Zyphra/ZONOS3-Mini`) | `ggml`/GGUF (`backbone-ptq`, CPU) | 1.1 GB | 35 MB binaries (48 MB HF `.venv`) | ~10.1 s (incl. spk encode; 22.02 s wall) | **11.90 s** (3.65 s LM + 8.25 s decode) | 16.60 s | **0.708** | 44.1 kHz | [`03-zonos3-mini/`](03-zonos3-mini/) |
| 4 | **OmniVoice** (`k2-fsa/OmniVoice`) | PyTorch CPU (`fp32`) | 3.1 GB | 1.9 GB (CPU PyTorch) | 2.86 s | 201.54 s | 11.49 s | 17.541 | 24 kHz | [`04-omnivoice/`](04-omnivoice/) |
| 5 | **OmniVoice Bengali** (`sawon19/omnivoice-bengali`) | PyTorch CPU (`fp32`) | 3.1 GB | 1.9 GB (CPU PyTorch) | 3.17 s | 218.88 s | 11.44 s | 19.133 | 24 kHz | [`05-omnivoice-bengali/`](05-omnivoice-bengali/) |
| 6 | **Bengali CosyVoice3** (`kawshikbuet17/bengali-cosyvoice3-tts`) | PyTorch + ONNX Runtime (`fp32`) | 9.1 GB (full repo) | 6.2 GB (9.1 MB code) | 40.73 s | 158.99 s | 16.24 s | 9.790 | 24 kHz | [`06-bengali-cosyvoice3/`](06-bengali-cosyvoice3/) |
| 7 | **Bangladeshi Bangla StyleTTS 2** (`EMTIAZZ/bangladeshi-bangla-tts-styletts2`) | PyTorch CPU (`fp32`) + `espeak-ng` | 1.5 GB (732 MB ckpt + aux + repo) | 1.9 GB (CPU PyTorch) | 19.15 s | 19.40 s | 13.40 s | 1.448 | 24 kHz | [`07-styletts2-bangla/`](07-styletts2-bangla/) |

*RTF = Generation Time ÷ Audio Duration (lower is faster; `< 1.0` means faster than real time on CPU).*

## Notes

- **Reference prompts:**
  - `01-indic-tiny-tts-bengali` uses its built-in `female` and `male` speakers (no prompt audio needed).
  - `02-voxtream3`, `03-zonos3-mini`, and `06-bengali-cosyvoice3` used a 6 s clip trimmed from `01-indic-tiny-tts-bengali/output_female.wav`.
  - `04-omnivoice` and `05-omnivoice-bengali` used `reference_voices/Charon.wav` + `Charon.txt` shipped in `sawon19/omnivoice-bengali`.
  - `07-styletts2-bangla` used `adiba_ref.wav` shipped in its Hugging Face repo.
- All runs were executed sequentially (one at a time) so timings reflect uncontended 4-vCPU performance.
- **ZONOS3-Mini** logs reported `16.80 s` (`252` frames decoded) internally and `16.60 s` via `ffprobe`; `RTF 0.708` is computed from the exact internal `3.653 s + 8.25 s = 11.903 s` generation time over `16.80 s`.
