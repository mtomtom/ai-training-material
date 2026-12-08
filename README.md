# Machine learning training exercises

Three hands-on exercises in machine learning for plant and biological science, run in this order, plus an optional extra. Each one is a Jupyter notebook that runs in **Google Colab** on a free GPU, so you don't need to install anything.

| # | Exercise | What you learn | Open |
|---|---|---|---|
| 1 | [**Leaf images: PlantVillage and BioCLIP**](01_plantvillage/) | Finding and judging a dataset (FAIR principles, licences, metadata), zero-shot image classification, and how models learn shortcuts | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/01_plantvillage/plantvillage.ipynb) |
| 2 | [**Autoencoders on handwritten digits**](02_autoencoder/) | Training a network, compression and latent spaces, reading labels from learned features, and dense versus convolutional networks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/02_autoencoder/autoencoder.ipynb) |
| 3 | [**Build, fine-tune and prompt a language model: GuppyLM**](03_guppylm/) | Training a tiny LLM from scratch, fine-tuning Gemma with LoRA, and prompting a larger model | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/03_guppylm/guppy_course.ipynb) |

**Extra exercise**

| # | Exercise | What you learn | Open |
|---|---|---|---|
| Extra | [**Plant DNA language model: PlantCAD**](extra_plantcad/) | DNA embeddings, masked-base prediction, and zero-shot scoring of maize SNPs | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/extra_plantcad/plantcad.ipynb) |

## Before the session

You need:

1. **A Google account**, to use [Google Colab](https://colab.research.google.com). The free tier is enough.
2. **For exercise 3 only: a free [Hugging Face](https://huggingface.co) account** with access to Gemma. Do this in advance, because approval can take a few minutes:
   1. Sign up at [huggingface.co/join](https://huggingface.co/join).
   2. Open [huggingface.co/google/gemma-3-270m-it](https://huggingface.co/google/gemma-3-270m-it) and accept the licence.
   3. Go to *Settings → Access Tokens* and create a token with **Read** access. Copy it somewhere safe.

## Running an exercise in Colab

1. Click the **Open in Colab** badge for the exercise above.
2. Choose *Runtime → Change runtime type → **T4 GPU*** and click *Save*.
3. Choose *File → Save a copy in Drive*, so your answers and changes are kept.
4. Run the cells in order with **Shift + Enter**.

**Exercise 3, Hugging Face token:** in Colab, click the 🔑 **Secrets** icon in the left sidebar, add a secret named `HF_TOKEN` with your token as the value, and switch on *Notebook access*. The notebook reads it from there. If you skip this, the notebook asks you to paste the token into a box instead.

Free Colab GPUs are shared, so sometimes none is available, and sessions end after a period of inactivity. If that happens, reconnect and run the cells again from the top.

## Running on your own computer

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/ml-training-exercises.git
cd ml-training-exercises
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyter torch torchvision matplotlib scikit-learn pandas
jupyter notebook
```

Open a notebook from inside its folder. Each notebook installs any extra libraries it needs in its first cells.

| Exercise | Runs on a laptop? |
|---|---|
| 1. PlantVillage | Yes, slower without a GPU. The photo-upload step uses Colab, so on a laptop you set the file path by hand. |
| 2. Autoencoder | Yes, including Apple Silicon. |
| 3. GuppyLM | Yes, including Apple Silicon. Part 2 (fine-tuning) is slow without a GPU. |
| Extra: PlantCAD | **No.** It needs an NVIDIA GPU, so use Colab. |

## What each exercise downloads

Nothing large is stored in this repository. The notebooks fetch these at run time:

| Exercise | Downloads | Size | Account needed |
|---|---|---|---|
| 1 | Sample of the [PlantVillage dataset](https://github.com/spMohanty/PlantVillage-Dataset) (1,140 images), [BioCLIP](https://huggingface.co/imageomics/bioclip) model | ~0.6 GB | No |
| 2 | MNIST, via torchvision | ~12 MB | No |
| 3 | [Gemma 3 270M](https://huggingface.co/google/gemma-3-270m-it), [Gemma 4 E2B GGUF](https://huggingface.co/google/gemma-4-E2B-it-qat-q4_0-gguf) | ~5 GB | Hugging Face, with the Gemma licence accepted |
| Extra | [PlantCaduceus_l32](https://huggingface.co/kuleshov-group/PlantCaduceus_l32) model, [PlantCaduceus code](https://github.com/kuleshov-group/PlantCaduceus), maize B73 chromosome 1 from [MaizeGDB](https://download.maizegdb.org/Zm-B73-REFERENCE-NAM-5.0/), PyTorch and mamba-ssm | ~4 GB, mostly PyTorch | No |

## For facilitators

Each exercise folder has a README with timings, expected results, known problems and a fallback plan. **Run every notebook on a free Colab account the week before a course.** Colab updates its preinstalled libraries regularly, and the extra PlantCAD exercise pins old versions that are the most likely to break.

## Credits and licences

These exercises build on other people's work. Please keep these credits if you reuse them.

- **PlantVillage dataset:** Hughes & Salathé (2015), [arXiv:1511.08060](https://arxiv.org/abs/1511.08060). CC BY-SA 3.0.
- **BioCLIP:** Stevens et al. (2024), Imageomics Institute. [Model card](https://huggingface.co/imageomics/bioclip).
- **PlantCaduceus (PlantCAD):** Zhai et al., Kuleshov group. [GitHub](https://github.com/kuleshov-group/PlantCaduceus), Apache 2.0.
- **GuppyLM:** Arman Hossain. [GitHub](https://github.com/arman-bd/guppylm). The `03_guppylm/guppylm/` package is copied from it; see [its notice](03_guppylm/guppylm/NOTICE.md).
- **Gemma** models: Google, under the [Gemma terms of use](https://ai.google.dev/gemma/terms).
- **MNIST:** LeCun, Cortes & Burges.
