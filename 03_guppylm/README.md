# Exercise 3: Build, fine-tune and prompt a language model — GuppyLM

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/03_guppylm/guppy_course.ipynb)

Participants make a chatbot called **Guppy**, a small fish who loves food, in three different ways, then compare them on the same questions:

| Part | Approach | Model | What they learn |
|---|---|---|---|
| 1 | Train from scratch | GuppyLM, 8.7M parameters | Data, tokens, tensors, the training loop |
| 2 | Fine-tune | Gemma 3 270M with LoRA | What pre-training gives you, and how LoRA adapts a model cheaply |
| 3 | Prompt | Gemma 4 E2B (4-bit GGUF) | How far a written description gets you with no training |

- **Format:** 1.5–2 hours. About 15 minutes of GPU time, plus downloads.
- **Runtime:** Colab, T4 GPU. Also runs on a laptop, including Apple Silicon.
- **Accounts:** Google, plus a **Hugging Face account with the Gemma licence accepted** for Part 2. See [Before the session](../README.md#before-the-session).
- **Disk:** about 5 GB, mostly the Part 3 model.

## How the notebook finds its code

The notebook imports the `guppylm` package in this folder. When opened from GitHub in Colab, its first code cell clones this repository and works from `ml-training-exercises/03_guppylm`. When run from a local clone, it uses the folder it is in. If this repository can't be reached (for example, before it is published), the cell prints a message and uses the original [arman-bd/guppylm](https://github.com/arman-bd/guppylm) project instead, at the same version, so the code is identical. Training data, checkpoints and downloaded models go into `outputs/` and `models/` here, which git ignores.

`guppylm/` is copied from [arman-bd/guppylm](https://github.com/arman-bd/guppylm); see [guppylm/NOTICE.md](guppylm/NOTICE.md).

## Facilitator notes

- **Hugging Face access is the main blocker.** Ask participants to create an account, accept the [Gemma 3 270M licence](https://huggingface.co/google/gemma-3-270m-it) and create a Read token **before** the session. In Colab, the token goes in the 🔑 Secrets panel as `HF_TOKEN`, with *Notebook access* switched on. If that fails, the cell falls back to a paste-in box.
- **Part 3 installs `llama-cpp-python`, which compiles code** and can take 5–10 minutes on Colab. Start it before the Part 2 discussion. Gemma 4 support needs a recent llama.cpp, so check on your test run that the installed version loads the model.
- **Part 2 is slow without a GPU.** Laptop users without one should switch to Colab for Part 2.
- **Expected results.** Record them here after your test run:
  - Part 1 final test loss (3,000 steps): ____
  - Part 2, Paris test: hits before fine-tuning ____ / after ____
