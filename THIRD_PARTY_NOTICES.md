# Third-party software in LLM-Life

LLM-Life ships, or downloads on the player's PC, the components below. Each stays under its own
license; the license texts are at the linked sources.

## Programs and libraries shipped in the release files

| Component | Used for | License | Source |
|---|---|---|---|
| whisper.cpp (whisper-server, ggml) | speech recognition | MIT | https://github.com/ggml-org/whisper.cpp (commit 4834a2327d008ace3ec5a9ed00f51454bcabbc1c) |
| omnivoice.cpp (tts-server, ggml) | NPC voices | MIT | https://github.com/ServeurpersoCom/omnivoice.cpp (commit 53e6c2066150802ad3cd4b655b31c696e78e0019) |
| FFmpeg 8.1 (BtbN LGPL static build) | audio decoding and encoding | LGPL-3.0 | https://github.com/BtbN/FFmpeg-Builds, source: https://ffmpeg.org/download.html |
| NVIDIA CUDA runtime 12.8 (cudart, cuBLAS, cuBLASLt) | GPU acceleration | NVIDIA CUDA Toolkit EULA (redistributable files) | https://docs.nvidia.com/cuda/eula/ |
| Microsoft Visual C++ runtime (msvcp140, vcruntime140, vcomp140) | C++ runtime | Microsoft Visual C++ Redistributable license | https://visualstudio.microsoft.com/license-terms/ |
| Python 3.14 runtime | the server and launcher | PSF-2.0 | https://www.python.org/ |
| Nuitka runtime | compiles the server and launcher | AGPL-3.0 with the Nuitka Runtime Library Exception (compiled programs are not covered) | https://github.com/Nuitka/Nuitka |
| Tcl/Tk | the launcher window | Tcl/Tk license (BSD-style) | https://www.tcl.tk/ |
| Sun Valley ttk theme (sv-ttk) | the launcher's look | MIT | https://github.com/rdbende/Sun-Valley-ttk-theme |
| pollnet | the game's network bridge | MIT | https://github.com/probable-basilisk/pollnet |
| zlib (zlib1.dll, a pollnet dependency) | compression | Zlib | https://zlib.net/ |
| OpenAL Soft (soft_oal.dll) | in-game audio | LGPL-2.0-or-later | https://github.com/kcat/openal-soft |

FFmpeg is used unmodified as a separate program (`app\tools\ffmpeg.exe`); its license text ships
beside it (`ffmpeg-LICENSE.txt`).

## Python packages compiled into the server

| Package | Version | License |
|---|---|---|
| aiohappyeyeballs | 2.6.1 | PSF-2.0 |
| aiohttp | 3.13.5 | Apache-2.0 AND MIT |
| aiosignal | 1.4.0 | Apache-2.0 |
| annotated-types | 0.7.0 | MIT |
| anyio | 4.13.0 | MIT |
| attrs | 26.1.0 | MIT |
| certifi | 2026.2.25 | MPL-2.0 |
| click | 8.3.2 | BSD-3-Clause |
| colorama | 0.4.6 | BSD-3-Clause |
| fastapi | 0.135.3 | MIT |
| frozenlist | 1.8.0 | Apache-2.0 |
| greenlet | 3.4.0 | MIT AND PSF-2.0 |
| h11 | 0.16.0 | MIT |
| honker | 0.2.6 | MIT OR Apache-2.0 |
| httpcore | 1.0.9 | BSD-3-Clause |
| httpx | 0.28.1 | BSD-3-Clause |
| httpx-sse | 0.4.3 | MIT |
| idna | 3.11 | BSD-3-Clause |
| importlib_metadata | 9.0.0 | Apache-2.0 |
| Jinja2 | 3.1.6 | BSD-3-Clause |
| jsonschema | 4.26.0 | MIT |
| jsonschema-specifications | 2025.9.1 | MIT |
| MarkupSafe | 3.0.3 | BSD-3-Clause |
| mcp | 1.27.1 | MIT |
| msgspec | 0.21.1 | BSD-3-Clause |
| multidict | 6.7.1 | Apache-2.0 |
| numpy | 2.4.4 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| propcache | 0.4.1 | Apache-2.0 |
| psutil | 7.2.2 | BSD-3-Clause |
| pydantic | 2.13.0 | MIT |
| pydantic_core | 2.46.0 | MIT |
| pydantic-settings | 2.14.1 | MIT |
| PyJWT | 2.13.0 | MIT |
| python-dotenv | 1.2.2 | BSD-3-Clause |
| python-multipart | 0.0.26 | Apache-2.0 |
| python-ulid | 3.1.0 | MIT |
| pytrovich | 0.2.0 | MIT |
| pywin32 | 311 | PSF-2.0 |
| PyYAML | 6.0.3 | MIT |
| referencing | 0.37.0 | MIT |
| rpds-py | 0.30.0 | MIT |
| SQLAlchemy | 2.0.51 | MIT |
| sse-starlette | 3.4.4 | BSD-3-Clause |
| starlette | 1.0.0 | BSD-3-Clause |
| typing_extensions | 4.15.0 | PSF-2.0 |
| typing-inspection | 0.4.2 | MIT |
| uvicorn | 0.44.0 | BSD-3-Clause |
| winloop | 0.6.3 | MIT |
| yarl | 1.23.0 | Apache-2.0 |
| zipp | 4.1.0 | MIT |

## Models downloaded from Hugging Face (not part of the release files)

The launcher downloads these on the player's PC, from the pinned commits below.

| Model | License | Source |
|---|---|---|
| OmniVoice GGUF (omnivoice-base-Q4_K_M, omnivoice-tokenizer-Q4_K_M), from k2-fsa/OmniVoice | **CC-BY-NC-4.0: non-commercial use only**, attribution required | https://huggingface.co/Serveurperso/OmniVoice-GGUF (commit 017094167b5c9ed565a5076ac9b3b93c5ecf5c73), https://huggingface.co/k2-fsa/OmniVoice |
| Whisper medium (ggml-medium-q8_0), by OpenAI, converted by ggerganov | MIT | https://huggingface.co/ggerganov/whisper.cpp (commit 5359861c739e955e79d9a303bcbc70fb988958b1) |

Passing on a filled `llm-life-cache` folder passes on these model files under their licenses.

## Services

NPC dialogue runs on language models through OpenRouter (https://openrouter.ai), with the player's
own key and account, under OpenRouter's terms.
