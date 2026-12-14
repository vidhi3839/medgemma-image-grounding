# Do MedGemma's Explanations Follow the Image?
CS6180 Generative AI, Team 29 

## What this does
Tests whether MedGemma-4B-IT answers and explanations follow the pediatric chest X-ray it is given.
200 test images (100 normal, 100 pneumonia, seed 42) x 6 conditions: original, same-class swap, opposite-class swap, gray, noise, text-only.
Also: blank-reference contrastive scoring, development-set cutoff, explanation keyword analysis, prompt-order test, word-level contrast.

## Files
- `Team29_MedGemma_Image_Grounding.ipynb` - the full analysis, run top to bottom in Google Colab (T4 GPU), outputs saved.
- `manual_review/review_sheet_filled.xlsx` - my blind manual review sheet (93 distinct explanation texts).
- `requirements.txt` - exact package versions used for the reported results (Colab T4, Python 3.13). The notebook's first cell installs the packages without pinning; to reproduce exactly, run `pip install -r requirements.txt` instead.
- `results/` - saved result tables, config and package versions (main_scores_v1.csv, main_explanations_v1.csv, dev_scores_v1.csv, token_contrast_v1.csv, config_v1.json, pip_freeze_v1.txt, ...).

## How to run (Google Colab, T4 GPU)
The notebook reads and saves files in a Google Drive folder called `MedGemma_Project`, so set that up first.
1. In your Google Drive (My Drive) create a folder named `MedGemma_Project`.
2. Upload these two files from `results/` into that folder:
   - `medgemma_200_image_sample.csv`
   - `image_pairings.csv`
3. In Colab, open the notebook and choose a T4 GPU runtime. Under Secrets, add `Colab-MedGemma` (a Hugging Face access token) and `Kaggle` (a Kaggle API token), and turn on notebook access for both. Accept the MedGemma license on its Hugging Face page (huggingface.co/google/medgemma-4b-it).
4. Run all cells in order. 

## Settings
Prompt, seeds, 4-bit nf4 loading, greedy decoding, max 100 new tokens are saved in `config_v1.json`.
