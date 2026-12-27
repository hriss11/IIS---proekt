# Burn Degree Classification (DNN vs CNN)
Transfer learning and generative data augmentation for classifying skin images into four classes: **no burn, first-degree, second-degree and third-degree burn**.

> Research project only. This is not a medical device and must not be used for diagnosis.

## Dataset

| Class | Total | Train | Validation | Test |
|---|---|---|---|---|
| First degree | 470 | 329 | 70 | 71 |
| Second degree | 388 | 272 | 58 | 58 |
| Third degree | 165 | 115 | 25 | 25 |
| No burn | 337 | 236 | 51 | 50 |
| **Total** | **1360** | **952** | **204** | **204** |

The images are not included in this repository. Sources:

- Burns (YOLO labels): [Skin Burn Dataset](https://www.kaggle.com/datasets/shubhambaid/skin-burn-dataset) on Kaggle
- No burn: [Collected and Categorized Wound Images](https://www.kaggle.com/datasets/ibrahimfateen/wound-classification) on Kaggle (Normal, Bruises, Abrasions and Cut folders)

## Method

- **Preprocessing:** removal of corrupt, very small and duplicate images (MD5 and perceptual hash), YOLO labels converted to one class per image, stratified 70/15/15 split with a fixed seed.
- **Baselines:** fully connected network (DNN) and a CNN with four convolution blocks.
- **Transfer learning:** ResNet50, EfficientNet-B0 and MobileNetV3-Large, with a frozen backbone and with fine-tuning.
- **Generative augmentation:** Stable Diffusion v1.5 image-to-image on training images of the smaller burn classes.
- **Evaluation:** macro-F1, balanced accuracy, confusion matrices, Grad-CAM and error analysis.

## Results (test set, 204 images)

| Model | Accuracy | Macro-F1 | Burn-F1 |
|---|---|---|---|
| DNN | 0.466 | 0.457 | 0.436 |
| CNN | 0.490 | 0.506 | 0.515 |
| ResNet50 (frozen) | 0.652 | 0.643 | 0.611 |
| ResNet50 (fine-tuned) | 0.691 | 0.642 | 0.555 |
| EfficientNet-B0 (frozen) | 0.583 | 0.579 | 0.550 |
| EfficientNet-B0 (fine-tuned) | 0.740 | 0.716 | 0.660 |
| MobileNetV3 (frozen) | 0.691 | 0.682 | 0.625 |
| MobileNetV3 (fine-tuned) | 0.691 | 0.648 | 0.591 |
| EfficientNet-B0 (frozen + augmentation) | 0.627 | 0.627 | 0.603 |
| **EfficientNet-B0 (fine-tuned + augmentation)** | **0.745** | **0.720** | **0.659** |

*Burn-F1* is the macro-F1 over the three burn degrees only.

## How to run

1. Import `burn_degree_classification.ipynb` into Kaggle.
2. Add the two datasets above as inputs.
3. Turn on the GPU (T4) and Internet.
4. Run all cells.

## Limitations

- Labels come from public web datasets and were not verified by clinicians.
- Burn and no-burn images come from different sources, so the model may partly rely on differences in photo style.
- The dataset is small, especially for third-degree burns.
- The synthetic images were not reviewed by a medical expert.

## Author

Hristina Krstova
