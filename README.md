# Bangla TTS Local CPU Benchmark (Solutions 1–7)

Local CPU-only benchmark of 7 open-weight Bangla (Bengali) text-to-speech solutions, each installed in its own isolated `.venv` (or native C++/`ggml` build) on:

- **CPU:** 4 vCPU Intel(R) Xeon(R) CPU @ 2.00 GHz (`x86_64`, AVX2 / AVX-512)
- **RAM:** 15 GiB (+ 8 GiB swap)
- **GPU:** None (CPU-only)
- **OS:** Ubuntu 24.04 (Python 3.12.16)

## Test Script

> দাদুর সামনে মিতু গরম ইলিশ রাখতেই, জানালায় উঁকি দিল ভুতু। এক লাফে মাছ ছিনিয়েই সে ছুটল বৃষ্টিভেজা গলিতে! রাফি আটকাতে গিয়ে পিছলে পড়তেই, ভুতু চড়ে বসল দেয়ালে। তার সেই আয়েশি ভোজ দেখে হেসে উঠল রাফি, মিতু আর দাদু।

## Comparison Table

| # | Solution | Links | Backend (CPU) | One-Shot Voice Cloning | Model Size | `.venv` / Binary Size | Load Time | Generation Time | Audio Duration | RTF (Gen/Audio) | Sample Rate | Output Folder |
|---:|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | **Indic-Tiny-TTS Bengali** | [HF Model](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-bengali) (code bundled) | ONNX Runtime (CPU) | No (2 built-in voices: `female`, `male`) | 87 MB (ONNX; 99 MB repo) | 195 MB | 2.01 s | 3.23 s (F) / 2.82 s (M) | 17.30 s (F) / 16.29 s (M) | **0.187** (F) / **0.173** (M) | 24 kHz | [`01-indic-tiny-tts-bengali/`](01-indic-tiny-tts-bengali/) |
| 2 | **VoXtream3** | [HF Model](https://huggingface.co/herimor/voxtream3) · [GitHub](https://github.com/herimor/voxtream) | `llama.cpp` (GGUF `q8_0`, CPU) | **Yes** (3–15 s ref, any language) | 1.0 GB (639 MB + 367 MB Mimi) | 8.7 GB (default pip CUDA wheels) | 13.39 s | 16.11 s (first frame 2.41 s) | 18.00 s | **0.895** | 24 kHz | [`02-voxtream3/`](02-voxtream3/) |
| 3 | **ZONOS3-Mini** | [HF Model](https://huggingface.co/Zyphra/ZONOS3-Mini) · [GitHub](https://github.com/Zyphra/ZONOS3-Mini) | `ggml`/GGUF (`backbone-ptq`, CPU) | **Yes** (up to 60 s ref) | 1.1 GB | 35 MB binaries (48 MB HF `.venv`) | ~10.1 s (incl. spk encode; 22.02 s wall) | **11.90 s** (3.65 s LM + 8.25 s decode) | 16.60 s | **0.708** | 44.1 kHz | [`03-zonos3-mini/`](03-zonos3-mini/) |
| 4 | **OmniVoice** | [HF Model](https://huggingface.co/k2-fsa/OmniVoice) · [GitHub](https://github.com/k2-fsa/OmniVoice) | PyTorch CPU (`fp32`) | **Yes** (ref clip + transcript) | 3.1 GB | 1.9 GB (CPU PyTorch) | 2.86 s | 201.54 s | 11.49 s | 17.541 | 24 kHz | [`04-omnivoice/`](04-omnivoice/) |
| 5 | **OmniVoice Bengali** | [HF Model](https://huggingface.co/sawon19/omnivoice-bengali) · [Base GitHub](https://github.com/k2-fsa/OmniVoice) | PyTorch CPU (`fp32`) | **Yes** (ref clip + transcript) | 3.1 GB | 1.9 GB (CPU PyTorch) | 3.17 s | 218.88 s | 11.44 s | 19.133 | 24 kHz | [`05-omnivoice-bengali/`](05-omnivoice-bengali/) |
| 6 | **Bengali CosyVoice3** | [HF Model](https://huggingface.co/kawshikbuet17/bengali-cosyvoice3-tts) · [GitHub](https://github.com/kawshikbuet17/CosyVoice3-TTS-Bengali-Finetuning) | PyTorch + ONNX Runtime (`fp32`) | **Yes** (cross-lingual ref clip) | 9.1 GB (full repo) | 6.2 GB (9.1 MB code) | 40.73 s | 158.99 s | 16.24 s | 9.790 | 24 kHz | [`06-bengali-cosyvoice3/`](06-bengali-cosyvoice3/) |
| 7 | **Bangladeshi Bangla StyleTTS 2** | [HF Model](https://huggingface.co/EMTIAZZ/bangladeshi-bangla-tts-styletts2) (code bundled) | PyTorch CPU (`fp32`) + `espeak-ng` | Partial (single-speaker; ref clip for style/prosody only) | 1.5 GB (732 MB ckpt + aux + repo) | 1.9 GB (CPU PyTorch) | 19.15 s | 19.40 s | 13.40 s | 1.448 | 24 kHz | [`07-styletts2-bangla/`](07-styletts2-bangla/) |

*RTF = Generation Time ÷ Audio Duration (lower is faster; `< 1.0` means faster than real time on CPU).*

## One-Shot / Zero-Shot Voice Cloning Support

- **Full one-shot / zero-shot voice cloning (5 solutions):**
  - **VoXtream3** — clones from a 3–15 s prompt audio in any language (up to 30 s used; no prompt transcript required).
  - **ZONOS3-Mini** — clones from up to 60 s of reference audio via speaker embedding or raw reference codec codes.
  - **OmniVoice** — clones from a short reference audio clip plus its transcript (also supports text-prompted Voice Design).
  - **OmniVoice Bengali** — clones from a short reference audio clip plus its transcript (ships `Charon` and `Kore` reference clips).
  - **Bengali CosyVoice3** — supports cross-lingual zero-shot voice cloning from a short reference audio clip.
- **Style/prosody conditioning only (1 solution):**
  - **Bangladeshi Bangla StyleTTS 2** — trained on a single Bangladeshi Bangla speaker; accepts a reference clip to guide speaking style/prosody, but voices far from the training speaker clone poorly.
- **No voice cloning (1 solution):**
  - **Indic-Tiny-TTS Bengali** — fixed to 2 built-in speakers (`female`, `male`).

## Installation Instructions (Ubuntu 24.04, CPU-Only)

Each solution was installed in its own isolated virtual environment under a base workspace directory (e.g. `~/tts-bench/<solution>/`).

### Common System Prerequisites

```bash
sudo apt-get update
sudo apt-get install -y \
  espeak-ng ffmpeg libsndfile1 libsox-dev sox libportaudio2 \
  curl pkg-config git cmake gcc g++
```

For **ZONOS3-Mini** (solution #3), a stable **Rust / Cargo** toolchain (`rustc`, `cargo`) is also required to compile its `zyphra-textnorm` C library.

---

### 1. Indic-Tiny-TTS Bengali

- **Repo:** https://huggingface.co/sulabhkatiyar/indic-tiny-tts-bengali
- **Notes:** Runs natively on CPU via ONNX Runtime — no PyTorch or `espeak-ng` needed.

```bash
mkdir -p ~/tts-bench/01-indic-tiny-tts-bengali
cd ~/tts-bench/01-indic-tiny-tts-bengali

python3 -m venv .venv
.venv/bin/pip install --upgrade pip huggingface_hub onnxruntime numpy

.venv/bin/python -c "
from huggingface_hub import snapshot_download
snapshot_download('sulabhkatiyar/indic-tiny-tts-bengali', local_dir='model')
"
```

**Run inference (`voice="female"` or `"male"`):**

```python
import sys
sys.path.insert(0, "model")
from indic_tiny_tts import TinyTTSOnnx

tts = TinyTTSOnnx.from_pretrained("model")
wav = tts.synthesize("আপনার বাংলা টেক্সট", voice="female", seed=0)
tts.save_wav(wav, "output.wav")
```

---

### 2. VoXtream3

- **Repos:** https://huggingface.co/herimor/voxtream3 · https://github.com/herimor/voxtream
- **Gotchas encountered:**
  1. Installing `voxtream==0.3.0` directly can trigger compiling `llama-cpp-python` from source (slow). Install the prebuilt CPU wheel first.
  2. Default `pip install voxtream==0.3.0` pulls CUDA PyTorch wheels (`~8.7 GB` `.venv`); pre-installing CPU-only `torch`/`torchaudio` can shrink this significantly.
  3. `torch.hub.load` for the speaker encoder (`PalabraAI/redimnet2:main`) can hit a GitHub API `403` rate limit during fork validation. Pre-cloning the repo into `~/.cache/torch/hub/PalabraAI_redimnet2_main` and stubbing `torch.hub._validate_not_a_forked_repo` avoids it.
  4. Avoid running concurrently with other OpenMP/GGML jobs on small CPU VMs, as thread contention severely slows synthesis.

```bash
mkdir -p ~/tts-bench/02-voxtream3
cd ~/tts-bench/02-voxtream3

python3 -m venv .venv
.venv/bin/pip install --upgrade pip

# Install prebuilt CPU llama-cpp-python wheel first to skip source build
.venv/bin/pip install --no-cache-dir \
  --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cpu \
  "llama-cpp-python>=0.3.0" --only-binary=llama-cpp-python

# Install VoXtream3
.venv/bin/pip install --no-cache-dir voxtream==0.3.0

# Pre-clone speaker encoder to avoid GitHub API 403 in torch.hub.load
mkdir -p ~/.cache/torch/hub
git clone --depth 1 https://github.com/PalabraAI/redimnet2.git \
  ~/.cache/torch/hub/PalabraAI_redimnet2_main
```

**Run inference (Bangla uses language code `bn`; first run downloads `herimor/voxtream3` and Mimi weights from HF):**

```python
import json
from pathlib import Path
import numpy as np
import soundfile as sf
import torch.hub

torch.hub._validate_not_a_forked_repo = lambda *a, **k: None

from voxtream.generator import SpeechGenerator, SpeechGeneratorConfig
from voxtream.resources import find_file
from voxtream.utils.generator import set_seed

config = SpeechGeneratorConfig(**json.load(open(find_file("configs/generator.json"))))
spk_rate_config = json.load(open(find_file("configs/speaking_rate.json")))

set_seed()
sg = SpeechGenerator(config, spk_rate_config)
frames = [frame for frame, _ in sg.generate_stream(
    prompt_audio_path=Path("ref_bn_female_6s.wav"),
    text="আপনার বাংলা টেক্সট",
    language="bn",
)]
sf.write("output.wav", np.concatenate(frames), config.mimi_sr)
```

---

### 3. ZONOS3-Mini

- **Repos:** https://huggingface.co/Zyphra/ZONOS3-Mini · https://github.com/Zyphra/ZONOS3-Mini
- **Notes:** Uses the native C++/`ggml` backend (`no Python at runtime`). The lightweight `.venv` is only used to download the GGUF weights from Hugging Face.
- **Gotcha encountered:** Building `third_party/zyphra-textnorm` compiles with Rust fat-LTO (`-C lto=fat -C codegen-units=1`) across 43 languages, which took **~9 minutes** on 4 vCPU.

```bash
mkdir -p ~/tts-bench/03-zonos3-mini
cd ~/tts-bench/03-zonos3-mini

git clone --depth 1 https://github.com/Zyphra/ZONOS3-Mini.git repo
git -C repo submodule update --init --depth 1 servers/ggml/ggml third_party/zyphra-textnorm

# Lightweight venv only to download GGUF model files
python3 -m venv .venv
.venv/bin/pip install --upgrade pip huggingface_hub
.venv/bin/python -c "
from huggingface_hub import hf_hub_download
for fn in ['gguf/backbone-ptq.gguf', 'gguf/zac-keep2.gguf', 'gguf/spk-encoder.gguf']:
    hf_hub_download('Zyphra/ZONOS3-Mini', filename=fn, local_dir='repo/servers/ggml')
"

# Build CPU CLI binaries
cmake -S repo/servers/ggml -B repo/servers/ggml/build -DCMAKE_BUILD_TYPE=Release
cmake --build repo/servers/ggml/build -j 4 --target zonos3-cli zac-cli spk-encoder-cli
```

**Run inference (pass `--max` to cap decoded frames at 15 Hz; e.g. `450` = max 30 s):**

```bash
repo/servers/ggml/build/zonos3-cli \
  repo/servers/ggml/gguf/backbone-ptq.gguf \
  --cpu \
  --tts "আপনার বাংলা টেক্সট" \
  output.wav \
  --clone ref_bn_female_6s.wav \
  --max 450 \
  --seed 42
```

---

### 4. OmniVoice

- **Repos:** https://huggingface.co/k2-fsa/OmniVoice · https://github.com/k2-fsa/OmniVoice
- **Notes:** Installing CPU-only `torch` and `torchaudio` first keeps `.venv` at ~1.9 GB instead of downloading multi-GB CUDA wheels.

```bash
mkdir -p ~/tts-bench/04-omnivoice
cd ~/tts-bench/04-omnivoice

python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
.venv/bin/pip install "omnivoice @ git+https://github.com/k2-fsa/OmniVoice.git" soundfile
```

**Run inference:**

```python
import torch, soundfile as sf
from pathlib import Path
from huggingface_hub import hf_hub_download, snapshot_download
from omnivoice import OmniVoice

snapshot_download("k2-fsa/OmniVoice")
ref_wav = hf_hub_download("sawon19/omnivoice-bengali", "reference_voices/Charon.wav")
ref_txt = Path(hf_hub_download("sawon19/omnivoice-bengali", "reference_voices/Charon.txt")).read_text(encoding="utf-8").strip()

model = OmniVoice.from_pretrained("k2-fsa/OmniVoice", device_map="cpu", dtype=torch.float32)
audio = model.generate(text="আপনার বাংলা টেক্সট", language="bn", ref_audio=ref_wav, ref_text=ref_txt)
sf.write("output.wav", audio[0].cpu().numpy().squeeze(), 24000)
```

---

### 5. OmniVoice Bengali

- **Repos:** https://huggingface.co/sawon19/omnivoice-bengali · https://github.com/k2-fsa/OmniVoice
- **Notes:** Uses the same `omnivoice` package in its own `.venv`. Ships two ready-to-use Bengali reference voices (`Charon` and `Kore`) under `reference_voices/`.

```bash
mkdir -p ~/tts-bench/05-omnivoice-bengali
cd ~/tts-bench/05-omnivoice-bengali

python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
.venv/bin/pip install "omnivoice @ git+https://github.com/k2-fsa/OmniVoice.git" soundfile
```

**Run inference:**

```python
import torch, soundfile as sf
from pathlib import Path
from huggingface_hub import hf_hub_download, snapshot_download
from omnivoice import OmniVoice

local_model = snapshot_download("sawon19/omnivoice-bengali")
ref_wav = hf_hub_download("sawon19/omnivoice-bengali", "reference_voices/Charon.wav")
ref_txt = Path(hf_hub_download("sawon19/omnivoice-bengali", "reference_voices/Charon.txt")).read_text(encoding="utf-8").strip()

model = OmniVoice.from_pretrained(local_model, device_map="cpu", dtype=torch.float32)
audio = model.generate(text="আপনার বাংলা টেক্সট", language="bn", ref_audio=ref_wav, ref_text=ref_txt)
sf.write("output_charon.wav", audio[0].cpu().numpy().squeeze(), 24000)
```

---

### 6. Bengali CosyVoice3

- **Repos:** https://huggingface.co/kawshikbuet17/bengali-cosyvoice3-tts · https://github.com/kawshikbuet17/CosyVoice3-TTS-Bengali-Finetuning
- **Gotchas encountered:**
  1. Upstream `requirements.txt` includes Linux GPU-only packages (`deepspeed`, `tensorrt-cu12`, `onnxruntime-gpu`). Skip those on CPU-only hosts and install `onnxruntime` + CPU `torch==2.5.1` / `torchaudio==2.5.1`.
  2. `x-transformers` can pull a newer `torch` version; re-pin `torch==2.5.1` and `torchaudio==2.5.1` with `--force-reinstall --no-deps` afterward.
  3. `cosyvoice.dataset.processor` imports `pyarrow`, which is missing if skipped, and newer `pyarrow` requires NumPy 2.x while CosyVoice3 pins `numpy<2` (`1.26.4`). Install **`pyarrow==18.1.0`**.
  4. The full HF repo download is ~9.1 GB (contains both `.pt` and `.onnx` weights plus `llm.rl.pt`).

```bash
mkdir -p ~/tts-bench/06-bengali-cosyvoice3
cd ~/tts-bench/06-bengali-cosyvoice3

git clone --depth 1 https://github.com/kawshikbuet17/CosyVoice3-TTS-Bengali-Finetuning.git repo
git -C repo submodule update --init --depth 1 third_party/Matcha-TTS

python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install torch==2.5.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cpu
.venv/bin/pip install \
  conformer==0.3.2 diffusers==0.29.0 hydra-core==1.3.2 HyperPyYAML==1.2.3 inflect==7.3.1 \
  librosa==0.10.2 lightning==2.2.4 matplotlib==3.7.5 networkx==3.1 "numpy<2" omegaconf==2.3.0 \
  onnxruntime openai-whisper protobuf pydantic rich soundfile \
  "transformers==4.51.3" "x-transformers>=1.42,<3" wetext==0.0.4 \
  huggingface_hub hf-xet gdown modelscope wget pyworld pyarrow==18.1.0

# Ensure torch/torchaudio stay aligned to 2.5.1+cpu
.venv/bin/pip install --force-reinstall --no-deps \
  torch==2.5.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cpu

.venv/bin/python -c "
from huggingface_hub import snapshot_download
snapshot_download('kawshikbuet17/bengali-cosyvoice3-tts', local_dir='model')
"
```

**Run inference (`cross_lingual` mode on CPU):**

```python
import sys, torch, soundfile as sf
from pathlib import Path

sys.path.insert(0, str(Path("repo").resolve()))
sys.path.insert(0, str(Path("repo/third_party/Matcha-TTS").resolve()))
from cosyvoice.cli.cosyvoice import AutoModel

cosyvoice = AutoModel(model_dir="model", load_trt=False, load_vllm=False, fp16=False)
prompted_text = "You are a helpful assistant.<|endofprompt|>আপনার বাংলা টেক্সট"
chunks = [
    out["tts_speech"]
    for out in cosyvoice.inference_cross_lingual(
        prompted_text, "ref_bn_female_6s.wav", stream=False, speed=1.0, text_frontend=False
    )
]
audio = torch.cat(chunks, dim=1).squeeze(0).cpu().numpy()
sf.write("output.wav", audio, int(cosyvoice.sample_rate))
```

---

### 7. Bangladeshi Bangla StyleTTS 2

- **Repo:** https://huggingface.co/EMTIAZZ/bangladeshi-bangla-tts-styletts2
- **Gotchas encountered:**
  1. `monotonic-align` fails to compile with `gcc` and is **only needed for training**, not inference. Do not install it; instead, inject a lightweight `monotonic_align` / `monotonic_align.core` stub into `sys.modules` before importing `StyleTTS2`'s `utils.py`.
  2. `bangla_infer.py` hardcodes `DEVICE = 'cuda'` and `/workspace/...` paths — override `DEVICE = "cpu"` and resolve `Utils/` paths relative to the extracted folder.
  3. Newer PyTorch defaults `torch.load` to `weights_only=True`; pass `weights_only=False` for `bangla_final_infer.pth`.
  4. `StyleTTS2/utils.py` and `meldataset.py` also import `matplotlib` and `pandas` at module level.
  5. Requires system `espeak-ng` (installed in Common System Prerequisites above).

```bash
mkdir -p ~/tts-bench/07-styletts2-bangla
cd ~/tts-bench/07-styletts2-bangla

python3 -m venv .venv
.venv/bin/pip install --upgrade pip huggingface_hub
.venv/bin/python -c "
from huggingface_hub import snapshot_download
snapshot_download('EMTIAZZ/bangladeshi-bangla-tts-styletts2', local_dir='model')
"

# Extract patched StyleTTS2 source and auxiliary models (ASR, F0, PLBERT)
cd model
tar -xzf styletts2_repo.tgz
tar -xzf styletts2_aux.tar.gz
cd ..

# Install CPU-only PyTorch and runtime deps (intentionally skipping monotonic-align)
.venv/bin/pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
.venv/bin/pip install phonemizer munch soundfile librosa pyyaml transformers \
  einops einops-exts scipy nltk matplotlib pandas tqdm
```

**Before running inference in Python (stub + `torch.load` compatibility):**

```python
import sys, types, torch

ma = types.ModuleType("monotonic_align")
ma.maximum_path = None
ma.mask_from_lens = None
ma.__path__ = []
ma_core = types.ModuleType("monotonic_align.core")
ma_core.maximum_path_c = None
sys.modules["monotonic_align"] = ma
sys.modules["monotonic_align.core"] = ma_core

_orig_load = torch.load
torch.load = lambda *a, **k: _orig_load(*a, **{**k, "weights_only": k.get("weights_only", False)})
```

Then follow the `inference(...)` logic in `model/bangla_infer.py` with `DEVICE = "cpu"`, `CKPT = "model/bangla_final_infer.pth"`, `REF = "model/adiba_ref.wav"`, `alpha = 0.0`, `beta = 0.0`, and resolving `Utils/...` paths relative to `model/`.

---

## Notes

- **Reference prompts:**
  - `01-indic-tiny-tts-bengali` uses its built-in `female` and `male` speakers (no prompt audio needed).
  - `02-voxtream3`, `03-zonos3-mini`, and `06-bengali-cosyvoice3` used a 6 s clip trimmed from `01-indic-tiny-tts-bengali/output_female.wav`.
  - `04-omnivoice` and `05-omnivoice-bengali` used `reference_voices/Charon.wav` + `Charon.txt` shipped in `sawon19/omnivoice-bengali`.
  - `07-styletts2-bangla` used `adiba_ref.wav` shipped in its Hugging Face repo.
- All runs were executed sequentially (one at a time) so timings reflect uncontended 4-vCPU performance.
- **ZONOS3-Mini** logs reported `16.80 s` (`252` frames decoded) internally and `16.60 s` via `ffprobe`; `RTF 0.708` is computed from the exact internal `3.653 s + 8.25 s = 11.903 s` generation time over `16.80 s`.
