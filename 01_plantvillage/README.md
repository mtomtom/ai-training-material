# Exercise 1: Leaf images — PlantVillage and BioCLIP

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/01_plantvillage/plantvillage.ipynb)

Participants take one real dataset through the whole workflow: **find → access → inspect → describe → model → stress test → reflect**. By the end they should be able to explain why a dataset that gives "99% accuracy" in papers can still produce a model that fails in a field.

- **Format:** 75 minutes, in pairs.
- **Runtime:** Colab, T4 GPU.
- **Accounts:** a Google account only. BioCLIP is a public model, so no Hugging Face login is needed.
- **Participants should bring:** a phone photo of a real leaf for Step 6, ideally on a cluttered background.

| Step | What participants do | Time |
|---|---|---|
| 0 | Setup | 5 min |
| 1 | Find the dataset and check its licence | 10 min |
| 2 | Access a sample from the official source | 5 min |
| 3 | Inspect it by eye and by numbers | 10 min |
| 4 | Describe it: mini-datasheet and Croissant metadata | 15 min |
| 5 | Classify with BioCLIP, no training | 10 min |
| 6 | Stress test with your own photo | 5 min |
| 7 | Shortcut learning: 8 pixels | 5 min |
| 8 | Reflect and score | 10 min |

## Facilitator notes

- **Why we don't use `load_dataset("mohanty/PlantVillage")`.** The official Hugging Face copy uses a *loading script* (`plant_village.py`) that downloads a 2 GB zip. Recent versions of the `datasets` library (4.0 onwards) no longer run loading scripts, so this route fails in current Colab. Step 2 explains this to participants as a FAIR lesson and uses a lightweight Git clone of the authors' GitHub repository instead.
- **Test the whole notebook on a free Colab account the week before.** Steps 5 and 6 (BioCLIP) have not yet been run end to end. Record your test-run accuracy figures here so you know what pairs should see:
  - Step 5, crop accuracy (14 classes): ____  Disease accuracy (38 classes): ____
- **Timing risk.** Step 2 downloads 1,140 images and takes about 3–4 minutes. Start it, then discuss the Step 1 results while it runs.
- **Shortcut-learning result (Step 7).** In testing, 8 border pixels predicted the 38-class label with about 26% accuracy, against 2.6% for guessing. Pairs will see a similar figure, varying slightly with the random sample.
- **Step 1 results change over time.** The number of PlantVillage copies on Hugging Face, and their download counts, change as people upload new ones.
- **Fallback.** If GitHub is slow on the day, the Step 2 download may not finish in time. Before the course, run Step 2 once, zip the resulting `pv/` folder and attach it to a [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) of this repository. On the day, participants can then download and unzip it in place of the Git clone:
  ```python
  !wget -q https://github.com/YOUR-GITHUB-USERNAME/ml-training-exercises/releases/download/<tag>/pv.zip && unzip -q pv.zip
  ```
  The PlantVillage licence (CC BY-SA 3.0) allows this, provided the credit and licence are kept with the copy.
