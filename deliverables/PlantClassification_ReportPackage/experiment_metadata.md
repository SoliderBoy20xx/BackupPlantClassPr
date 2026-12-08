# Plant Disease Classification — Experiment Metadata

> Consolidated reference for the final university report.
> Numerical cross-validation results are recalculated from the saved
> per-fold result files. Official-test results are reported separately.

Metadata generated: 2026-12-08 01:23

## 1. Dataset

- Dataset: bean disease Uganda
- Task: three-class image classification
- Image dimensions: 500 × 500 pixels
- Image format: RGB
- Dataset format: Hugging Face Dataset / Arrow

| Split | Images |
|---|---:|
| Training | 1,034 |
| Validation | 133 |
| Official test | 128 |
| **Total** | **1,295** |

### Class distribution

| Class | Training | Validation | Official test |
|---|---:|---:|---:|
| Angular leaf spot | 345 | 44 | 43 |
| Bean rust | 348 | 45 | 43 |
| Healthy | 341 | 44 | 42 |

- Development data (training + validation): 1,167 images.
- Official test set: 128 images, held out from cross-validation.
- Cross-validation: stratified five-fold evaluation on development data.

## 2. Data augmentation and preprocessing

### TensorFlow CNN pipeline

- Random horizontal and vertical flips.
- Random rotation using Keras factor 0.08.
- Random translation: height and width factors 0.08.
- Random zoom: height and width factors 0.10.
- Random contrast: 0.15.
- Random brightness: factor 0.12, value range (0, 255).
- MobileNetV2 preprocessing maps pixel values from [0, 255] to [-1, 1].
- EfficientNetB3 receives pixel values in [0, 255] and uses its internal rescaling.

### PyTorch Transformer pipeline

- Random horizontal and vertical flips, probability 0.5.
- Random rotation: ±28.8 degrees, bilinear interpolation.
- Random affine translation: 0.08 horizontally and vertically.
- Random affine scale: 0.90–1.10.
- Color jitter: brightness 0.12 and contrast 0.15.
- Model-specific normalization resolved using timm.

### Balanced sampling

- Corrected CNN/Transformer pipelines use 3,000 sampled presentations per class per epoch.
- Total balanced epoch size: 9,000 presentations.
- Sampling with replacement is used for the smaller class datasets.
- The original MobileNetV2 balancing implementation was not subsequently revalidated for exact per-class counts; this limitation must be disclosed.
- TensorFlow and PyTorch augmentation implementations are conceptually similar, but are not pixel-identical.

## 3. Model configurations

| Model | Framework / architecture | Training strategy |
|---|---|---|
| MobileNetV2 | TensorFlow Keras, ImageNet pretrained | Frozen-backbone and fine-tuning comparison; last 30 backbone layers fine-tuned, BatchNorm frozen |
| EfficientNetB3 | TensorFlow Keras, ImageNet pretrained | Classifier training followed by fine-tuning of last 30 top-level backbone layers; BatchNorm frozen |
| ViT-Tiny | timm `vit_tiny_patch16_224`, ImageNet pretrained | Frozen backbone; trainable classification head |
| Swin-Tiny | timm `swin_tiny_patch4_window7_224`, ImageNet pretrained | Frozen backbone; trainable classification head |
| Hybrid | timm MobileNetV2 + ViT-Tiny, both ImageNet pretrained | Frozen feature extractors; trainable fusion classifier |

### Hybrid architecture

- CNN feature dimension: 1,280.
- ViT feature dimension: 192.
- Concatenated feature dimension: 1,472.
- Classifier: LayerNorm → Linear(1472, 256) → GELU → Dropout(0.3) → Linear(256, 3).
- Total parameters: 8,129,091.
- Trainable parameters: 380,803.
- Branch-specific normalization is applied inside the hybrid model.

### Transformer and hybrid training settings

- Input resolution: 224 × 224.
- ViT-Tiny and Swin-Tiny: up to 10 epochs, early stopping patience 3.
- Hybrid: up to 5 epochs, early stopping patience 2.
- ViT-Tiny and Swin-Tiny: 9,000 balanced sampled presentations per epoch.
- Hybrid: 9,000 balanced sampled presentations per epoch, batch size 16.
- ViT-Tiny, Swin-Tiny and Hybrid use AdamW with learning rate 0.001 and weight decay 0.01.

## 4. Five-fold cross-validation results

Values are mean ± sample standard deviation (ddof=1) across the five folds.
All values are percentages.

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Weighted F1 |
|---|---:|---:|---:|---:|---:|
| MobileNetV2 (fine-tuned) | 93.15 ± 1.08 | 93.24 ± 1.07 | 93.17 ± 1.09 | 93.15 ± 1.07 | 93.13 ± 1.07 |
| EfficientNetB3 | 91.43 ± 1.57 | 91.69 ± 1.57 | 91.44 ± 1.56 | 91.46 ± 1.57 | 91.44 ± 1.57 |
| ViT-Tiny | 89.98 ± 1.86 | 90.26 ± 1.99 | 89.99 ± 1.85 | 89.99 ± 1.87 | Not recorded |
| Swin-Tiny | 95.80 ± 0.93 | 95.81 ± 0.93 | 95.82 ± 0.93 | 95.80 ± 0.93 | Not recorded |
| Hybrid MobileNetV2 + ViT-Tiny | 94.00 ± 2.34 | 94.11 ± 2.34 | 94.01 ± 2.33 | 94.03 ± 2.32 | Not recorded |

### Training time

| Model | Total recorded training time |
|---|---:|
| MobileNetV2 (fine-tuned) | Not included in this metadata; verify from original logs if needed |
| EfficientNetB3 | Not included in this metadata; verify from original logs if needed |
| ViT-Tiny | 68.58 min (1.14 h) |
| Swin-Tiny | 458.86 min (7.65 h) |
| Hybrid MobileNetV2 + ViT-Tiny | 91.59 min (1.53 h) |

### Parameter counts

| Model | Parameter count |
|---|---:|
| ViT-Tiny | 5.52 million |
| Swin-Tiny | 27.52 million |
| Hybrid MobileNetV2 + ViT-Tiny | 8,129,091 total; 380,803 trainable |
| MobileNetV2 | Not consolidated here |
| EfficientNetB3 | Not consolidated here |

## 5. Official test: Swin-Tiny five-model ensemble

The official test evaluation uses an ensemble of the five Swin-Tiny fold checkpoints.
Each model predicts class probabilities; the probabilities are averaged before selecting the final class.
These results are not the same as the individual-model cross-validation results.

Official test size: 128 images.

| Condition | Blur configuration | Accuracy | Macro precision | Macro recall | Macro F1 |
|---|---|---:|---:|---:|---:|
| Clean | No blur | 92.97% | 93.08% | 93.00% | 92.97% |
| Mild | Kernel 3, sigma 0.6 | 93.75% | 93.88% | 93.78% | 93.80% |
| Moderate | Kernel 5, sigma 1.2 | 92.19% | 92.43% | 92.21% | 92.22% |
| Strong | Kernel 7, sigma 2.0 | 84.38% | 87.26% | 84.44% | 84.16% |

### Official test confusion matrices

Class order: angular leaf spot, bean rust, healthy.

Clean:
```text
[[41,  2,  0],
 [ 5, 37,  1],
 [ 0,  1, 41]]
```

Mild:
```text
[[39,  4,  0],
 [ 2, 40,  1],
 [ 0,  1, 41]]
```

Moderate:
```text
[[41,  2,  0],
 [ 5, 37,  1],
 [ 1,  1, 40]]
```

Strong:
```text
[[42,  1,  0],
 [15, 27,  1],
 [ 2,  1, 39]]
```

### Robustness observations

- Mild blur produced a small accuracy increase relative to clean images (+0.78 percentage points); this should be described as an observed result, not proof that blur improves generalization.
- Moderate blur had a limited effect relative to clean evaluation.
- Strong blur reduced accuracy by 8.59 percentage points relative to clean evaluation.
- Under strong blur, bean rust was frequently confused with angular leaf spot (15 bean rust samples).
- Total official test evaluation time: approximately 2.61 minutes.

## 6. Methodological caveats and reporting rules

1. Cross-validation results and official test ensemble results must be presented separately.
2. The official test set was held out from the five-fold development evaluation.
3. The MobileNetV2 balancing implementation was not revalidated for exact per-class counts after a later concern; do not claim that this was verified.
4. The corrected balanced sampling procedure was used for EfficientNetB3 and the subsequent Transformer/hybrid experiments.
5. TensorFlow and PyTorch augmentation pipelines are not identical; describe them separately.
6. The Hybrid experiment did not save epoch-by-epoch history. Its saved files contain final fold metrics and loss only; do not create or infer training curves.
7. Training curves in the report are representative fold examples, not five-fold average curves:
   - MobileNetV2: fold 2 fine-tuning history.
   - EfficientNetB3: fold 1, frozen and fine-tuning stages.
   - ViT-Tiny: fold 1.
   - Swin-Tiny: fold 1.
8. Do not invent missing model parameter counts or training times.
9. Do not claim that any data-cleaning operation was performed unless it is supported by the actual notebook workflow.

## 7. Report figure inventory

Figures stored in `09_Report_Figures`:

- `augmentation_examples_pytorch.png`
- `augmentation_examples_tensorflow.png`
- `dataset_class_distribution.png`
- `dataset_class_examples.png`
- `efficientnetb3_fold1_training_curves.png`
- `mobilenetv2_fold2_finetuning_curves.png`
- `swin_tiny_fold1_training_curves.png`
- `vit_tiny_fold1_training_curves.png`

## 8. Source of numerical results

- Per-fold JSON result files under the project's `results` directory.
- Dataset counts and labels from the saved Hugging Face dataset.
- Augmentation and preprocessing configurations from the experiment notebooks.
- Official test ensemble metrics and confusion matrices from the saved Swin robustness evaluation.

This file is a consolidated working reference. Verify all final report tables against the original experiment artifacts before submission.