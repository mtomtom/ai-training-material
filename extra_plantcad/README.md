# Extra exercise: Plant DNA language model — PlantCAD

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/ml-training-exercises/blob/main/extra_plantcad/plantcad.ipynb)

[PlantCAD](https://github.com/kuleshov-group/PlantCaduceus) (PlantCaduceus) is a DNA language model pre-trained on 16 flowering plant genomes. Participants load the model, turn a DNA sequence into embeddings, predict a masked base, and score maize SNPs zero-shot.

- **Format:** about 30 minutes: 5–10 minutes of installation, then about 20 minutes of exercises.
- **Runtime:** Colab, T4 GPU. **An NVIDIA GPU is required**: the `mamba-ssm` library has no CPU or Apple Silicon version.
- **Accounts:** a Google account only.

## Facilitator notes

- **The installation is the fragile part.** The notebook pins `torch==2.3.1` (built for CUDA 12.1), `mamba-ssm==2.2.2` and `transformers==4.40.0`. These must match Colab's Python and CUDA versions, which Google updates without notice. Run the notebook on a free Colab account **the week before** every course.
  - If pip starts compiling `mamba-ssm` from source (the cell runs for more than about 5 minutes), no prebuilt wheel matched. Either wait (it can take 20+ minutes), or try the newer versions that the PlantCaduceus team now recommends in [docs/local-install.md](https://github.com/kuleshov-group/PlantCaduceus/blob/main/docs/local-install.md): `torch==2.5.1` (CUDA 12.4) with `mamba-ssm==2.2.4 causal-conv1d==1.5.0.post8 --no-build-isolation`, or a prebuilt wheel from the [mamba releases page](https://github.com/state-spaces/mamba/releases).
  - **Participants must restart the session** after the install cells (*Runtime → Restart session*), then continue from "Testing if mamba-ssm is installed successfully". Say this out loud: it is the most common place people get stuck.
- **Pinned code version.** The notebook clones PlantCaduceus at commit `5f28c15`, so changes to that repository can't break the zero-shot step. To update, change the commit hash in the clone cell and re-test.
- **Genome download.** All 190 example SNPs are on chromosome 1, so the notebook streams only chromosome 1 of the B73 reference (about 300 MB, which took about 10 seconds in testing) instead of the full 2 GB genome. If MaizeGDB is down, the zero-shot section can't run. The earlier sections don't need the genome.
- **Expected results.** Record them here after your test run:
  - Masked base at position 255: true base A, predicted probability for A: ____
  - First zero-shot scores in `scored_variants.vcf`: ____
