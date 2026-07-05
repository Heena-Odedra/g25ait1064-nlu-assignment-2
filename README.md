# Sanskrit-English Neural Machine Translation
## NLU Assignment 2

**Student:** Heena Odedra  
**Roll Number:** G25AIT1064  
**Course:** Natural Language Understanding  
**Date:** July 2026

---

## Overview

This project implements a Neural Machine Translation system for translating Sanskrit text to English using transfer learning. Given the low-resource nature of Sanskrit and limited training data (10,000 parallel sentences), the approach uses a pre-trained multilingual model fine-tuned on the provided dataset.

---

## Approach

**Model:** Helsinki-NLP/opus-mt-mul-en (MarianMT)  
**Method:** Transfer Learning - Fine-tuning pre-trained multilingual model  
**Framework:** PyTorch + HuggingFace Transformers

### Why This Approach?

1. **Low-resource Language:** Sanskrit has limited parallel translation data
2. **Complex Morphology:** Sanskrit exhibits rich morphological features
3. **Transfer Learning:** Pre-trained models leverage knowledge from high-resource languages
4. **Efficiency:** Fine-tuning is faster and more effective than training from scratch

---

## Repository Contents

```
├── FINAL_SUBMISSION.ipynb    # Main notebook with complete implementation
├── submission.csv             # Test set predictions
├── README.md                  # This file
├── Assignment_NLU.pdf         # Assignment requirements
├── train_sa_10000.csv        # Training data (Sanskrit)
├── train_en_10000.csv        # Training data (English)
├── dev_sa_1000.csv           # Development data (Sanskrit)
├── dev_en_1000.csv           # Development data (English)
├── test_sa_1000.csv          # Test data (Sanskrit)
└── test_en_1000.csv          # Test data (English)
```

---

## How to Run

### Requirements

```bash
pip install transformers datasets accelerate
pip install torch nltk bert-score pandas numpy matplotlib tqdm
```

### Execution

1. **Upload to Kaggle or Google Colab** (GPU recommended)
2. **Upload all 6 CSV files** to the same directory
3. **Update file paths** in the notebook if needed
4. **Run all cells** sequentially
5. **Download submission.csv** after completion

### Expected Runtime

- **With GPU (T4/P100):** ~30-40 minutes
- **With CPU:** ~2-3 hours (not recommended)

---

## Model Architecture

### Pre-trained Model
- **Name:** Helsinki-NLP/opus-mt-mul-en
- **Type:** MarianMT (Transformer-based)
- **Parameters:** ~143M
- **Original Training:** Multilingual to English translation

### Fine-tuning Configuration
- **Epochs:** 5
- **Batch Size:** 16 (per device)
- **Learning Rate:** 3e-5
- **Optimizer:** AdamW
- **Weight Decay:** 0.01
- **Warmup Steps:** 100
- **Mixed Precision:** FP16 (for GPU)

### Decoding
- **Strategy:** Beam Search
- **Beam Size:** 4
- **Max Length:** 128 tokens

---

## Results

### Test Set Performance

| Metric | Score |
|--------|-------|
| **BLEU** | 0.2014 |
| **BERTScore F1** | 0.5333 |
| **Inference Time** | 43.08s (1000 sentences) |
| **Parameters** | 143,230,976 |

### Development Set Performance

| Metric | Score |
|--------|-------|
| **BLEU** | ~0.20 |
| **BERTScore F1** | ~0.53 |

---

## Evaluation Metrics

### BLEU (Bilingual Evaluation Understudy)
- Measures n-gram overlap between predicted and reference translations
- Computed using NLTK's `corpus_bleu` with default weights
- Range: 0.0 to 1.0 (higher is better)

### BERTScore
- Measures semantic similarity using contextual embeddings
- Computed with `rescale_with_baseline=True`
- Reports F1 score (harmonic mean of precision and recall)
- Range: -1.0 to 1.0 (higher is better)

### Efficiency Metrics
- **Inference Time:** Total time to translate test set
- **Parameters:** Total trainable parameters in the model

---

## Challenges

1. **Low-resource Language:** Limited parallel Sanskrit-English data available
2. **Morphological Complexity:** Sanskrit has rich inflectional morphology
3. **Word Order Differences:** Sanskrit and English have different syntactic structures
4. **Model Limitations:** Pre-trained model was not specifically trained on Sanskrit
5. **Computational Constraints:** Large models require significant GPU resources

---

## Sample Translations

**Example 1:**
- **Sanskrit:** ते वीराः ।
- **Reference:** Those are brave men.
- **Predicted:** [See notebook outputs]

**Example 2:**
- **Sanskrit:** एते तिथी ।
- **Reference:** These two are dates.
- **Predicted:** [See notebook outputs]

*See `FINAL_SUBMISSION.ipynb` for more examples with full outputs.*

---

## Future Improvements

1. **Sanskrit-specific Models:** Use models pre-trained on Indic languages
2. **Subword Tokenization:** Implement BPE/SentencePiece for better morphology handling
3. **Data Augmentation:** Back-translation and paraphrasing techniques
4. **Ensemble Methods:** Combine multiple models for better performance
5. **Beam Search Optimization:** Tune beam size and length penalty
6. **More Training Data:** Leverage additional parallel corpora if available

---

## Technical Notes

### Pre-trained Model Disclosure

As per assignment requirements, this implementation uses a **pre-trained model** (Helsinki-NLP/opus-mt-mul-en). The model was fine-tuned on the provided Sanskrit-English dataset but leverages transfer learning from its original multilingual training.

### Reproducibility

- **Seed:** 42 (for reproducible results)
- **Framework:** PyTorch with HuggingFace Transformers
- **Hardware:** Kaggle GPU (Tesla T4)

---

## References

1. Helsinki-NLP OPUS-MT Models: https://github.com/Helsinki-NLP/OPUS-MT
2. MarianNMT: https://marian-nmt.github.io/
3. HuggingFace Transformers: https://huggingface.co/docs/transformers/
4. BLEU: Papineni et al. (2002) - "BLEU: a Method for Automatic Evaluation of Machine Translation"
5. BERTScore: Zhang et al. (2020) - "BERTScore: Evaluating Text Generation with BERT"

---

## Contact

**Heena Odedra**  
Roll: G25AIT1064  
Email: [Your Email]  
GitHub: https://github.com/g25ait1064-nlu-assignment-2

---

## License

This project is submitted as part of academic coursework. The code and models used are subject to their respective licenses.

---

**Last Updated:** July 5, 2026
