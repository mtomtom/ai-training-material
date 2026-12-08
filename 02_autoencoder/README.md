# Exercise 2: Autoencoders on handwritten digits

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/02_autoencoder/autoencoder.ipynb)

Participants train a network to squeeze 28 × 28 images of handwritten digits through 16 numbers and back, then explore what it learned:

1. Load MNIST.
2. Build and train a dense autoencoder.
3. Compare inputs with reconstructions.
4. Plot the 16-number latent space (PCA) coloured by digit, and interpolate between two digits.
5. Read the digit from the 16 numbers with a simple classifier, using only 1–1,000 labels per digit, and compare with raw pixels.
6. Train a convolutional autoencoder and compare it with the dense one.

- **Format:** about 45 minutes.
- **Runtime:** Colab, T4 GPU, or any laptop (CPU or Apple Silicon).
- **Accounts:** a Google account only, for Colab.

## Files

- `autoencoder.ipynb`: the exercise.
- `pretrained/autoencoder.pt` and `pretrained/conv_autoencoder.pt`: weights trained for longer than the notebook's 10 epochs. If training runs short of time, participants can load them with the cells inside the "Short of time?" boxes, which download them from this repository.

## Facilitator notes

- **Timing.** Training uses 10 epochs per model (`N_EPOCHS`), about 1–3 minutes on a T4. On a laptop CPU it can take 5–10 minutes per model. Reduce `N_EPOCHS` if needed.
- **Results from a 1-epoch local test:** test error 0.031 for the dense model and 0.018 for the convolutional model. Expect both to fall further with 10 epochs.
- **Results of section 6 (10 epochs, Apple Silicon):** test accuracy from the 16-number codes vs. raw pixels was 46% vs. 37% with 1 label per digit, 82% vs. 74% with 10, 88% vs. 86% with 100 and 90% vs. 89% with 1,000. The 1-label figures vary a lot with the random choice of images. The point to draw out: the codes help most when labels are scarce, and the gap closes as labels grow.
- **A good discussion point.** The convolutional model has about a third of the parameters of the dense one (141k against 438k), yet reconstructs better. The gain comes from its structure, not its size.
