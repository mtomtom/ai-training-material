# Presentation plan (sketch)

Three short talks, one before each exercise, plus a short wrap-up. The talks give just enough to start the exercise; the exercise does the teaching.

## The thread through the course

One recipe runs through all three exercises:

> **Learn a representation from lots of unlabelled data, then attach labels (or behaviour) cheaply.**

| | Exercise 1: PlantVillage | Exercise 2: Autoencoder | Exercise 3: GuppyLM |
|---|---|---|---|
| **Representation** | BioCLIP, pretrained by someone else (a black box) | Built by participants, from 60,000 unlabelled digits | GuppyLM from scratch, then Gemma pretrained by Google |
| **Attaching labels** | Text captions, no training (zero-shot) | A simple classifier and a few labels | LoRA fine-tuning, or just a prompt |
| **Is the evaluation honest?** | 8 background pixels predict the disease | Train vs. test error | Duplicate answers in train and test (Part 1) |

Three ideas recur in every talk. Name them each time:
1. **Everything is numbers.** Images are pixel grids, text is tokens, and models turn both into vectors (embeddings).
2. **Pretrained vs. trained yourself.** What does the model already know, and what do you have to teach it?
3. **Is the result real?** Accuracy is only as good as the test set.

## Suggested running order

| | Session | Time |
|---|---|---|
| | Talk 1: Data first | 15 min |
| 1 | PlantVillage | 75 min |
| | *Break* | |
| | Talk 2: How a network learns | 15–20 min |
| 2 | Autoencoder | 45–55 min |
| | *Break* | |
| | Talk 3: Language models | 20 min |
| 3 | GuppyLM | 90–120 min |
| | Wrap-up | 10–15 min |

About 5.5 hours plus breaks, so a full day. If time is short, GuppyLM Part 3 (prompting) can be shown as a demo instead of run.

---

## Talk 1: Data first (before PlantVillage)

**Goal:** participants know what a model is, why the data matters more than the model, and what "pretrained" and "zero-shot" mean.

1. **What machine learning is.** Examples in, a function out. One picture: *data → model → prediction*.
2. **The data is the foundation.** Where datasets come from, and what can go wrong: licences, missing metadata, many unofficial copies, bias in how photos were taken.
3. **FAIR in one slide:** Findable, Accessible, Interoperable, Reusable. Tell them they'll score a real dataset against it.
4. **Pretrained models.** Someone else trained BioCLIP on millions of labelled photos of organisms; we reuse it. Introduce **embeddings**: an image becomes a list of numbers, and similar images get similar numbers. Treat it as a black box for now; Exercise 2 opens it.
5. **Zero-shot.** Image and text land in the same space, so you can classify by comparing a photo with captions. The list of captions *is* the list of possible answers.
6. **The setup for the twist.** "Published models score 99% on this dataset. Keep that number in mind." Don't reveal the 8-pixel result; let them find it.

**Visuals:** a PlantVillage leaf on its plain background next to a field photo; a 2D sketch of image and caption vectors with arrows.

**Hand-over:** "Your job is to find this dataset, judge it, describe it properly, and see whether a model can read it."

---

## Talk 2: How a network learns (before the autoencoder)

**Goal:** participants understand the training loop, train vs. test, and supervised vs. unsupervised, so they can read the training cell line by line.

1. **Recap from Exercise 1.** BioCLIP: 24% on diseases with no training. The 8-pixel classifier: 24% from background alone. So how do models learn, and what do they actually learn?
2. **A network is a function with adjustable numbers (weights).** Layers, with a single neuron as a weighted sum.
3. **The training loop, in five steps.** These match the comments in the notebook's training cell: predict, measure the error (loss), work out the gradients (backpropagation), nudge the weights, repeat. One epoch is one pass over the data.
4. **Train vs. test.** Why we hold data back, and what overfitting looks like on a loss curve.
5. **Labels are expensive.** Supervised learning needs them. An autoencoder needs none: the image is its own target. Show the bottleneck diagram: 784 → 16 → 784.
6. **Latent space.** The 16 numbers are an embedding you built yourself. This is the same kind of thing BioCLIP gave you in Exercise 1.
7. **What to look for.** Do digits cluster without labels? How few labels are needed to read the digit from the code? (Section 6: 82% vs. 74% from raw pixels with 10 labels per digit.)

**Visuals:** the bottleneck diagram; a loss curve going down; an animation or sequence of gradient-descent steps on a simple curve.

**Hand-over:** "You'll train your own model, look inside it, and then see how far a handful of labels gets you."

---

## Talk 3: Language models (before GuppyLM)

**Goal:** participants know how text becomes numbers, what "predict the next token" means, and the difference between training from scratch, fine-tuning and prompting.

1. **Recap from Exercise 2.** Learn from unlabelled data, then add a few labels. Large language models are this recipe at an enormous scale.
2. **Text as numbers.** Tokens, a vocabulary, token IDs, then embeddings. Show one sentence being split into tokens.
3. **Next-token prediction.** The whole training objective. The text supplies its own labels, just as the autoencoder's image was its own target.
4. **The three ways to make a chatbot**, which are the three parts of the exercise:
   - **From scratch:** 8.7M parameters; you control everything, but it knows only what you show it.
   - **Fine-tune:** start from Gemma (pretrained, then trained to chat), adapt it with LoRA, which trains only about 1% of the weights.
   - **Prompt:** a bigger model, no training, just a description.
5. **Scale.** GuppyLM 8.7M → Gemma 270M → Gemma 4 about 2B effective. What does each step up buy you?
6. **What to look for.** Train vs. test loss (and what the duplicate answers in Part 1 do to it), whether fine-tuning makes Gemma forget facts (the Paris test), and which approach you would pick for your own problem.

**Visuals:** a tokenised sentence; a diagram of the stages (pre-training → fine-tuning → preference tuning, as in the notebook's Part 2 table); a LoRA diagram (a big frozen matrix plus two thin trainable ones).

**Hand-over:** "Same character, three ways. At the end you'll put them side by side."

---

## Wrap-up

1. **The recipe again**, with the table from the top of this page filled in from their own results.
2. **Choosing an approach for your own project:** how much labelled data you have, whether a suitable pretrained model exists, how much compute you have, and how you will test it honestly.
3. **Honest evaluation:** shortcuts, train/test leakage, and testing on data from somewhere else.
4. **Where to go next.** The extra PlantCAD exercise applies the same ideas to DNA: a language model whose "words" are bases, using masked-base prediction rather than next-token prediction (it needs an NVIDIA GPU, so Colab). Also mention BioCLIP 2, and fine-tuning BioCLIP on their own images.

## Before writing the slides

- Run all three notebooks once more and paste the real numbers into the talks (current Mac results: BioCLIP 50% crop / 24% disease; 8 pixels 24%; autoencoder codes vs. pixels 82% vs. 74% at 10 labels per digit).
- Decide whether the talks show code. Suggestion: one slide each, showing the cell participants will find hardest (Talk 2: the training loop; Talk 3: the tokenizer).
