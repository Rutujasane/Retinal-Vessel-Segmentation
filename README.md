# Retinal-Vessel-Segmentation
![Visual](visual.png)
## Project Overview

This project demonstrates an automated pipeline for segmenting blood vessels in retinal fundus images using a **U-Net** architecture with a **ResNet50** backbone. The model is trained and evaluated on the public **DRIVE dataset** to accurately identify vascular structures, a key task in diagnosing ophthalmic diseases.

### Key Features:

*   **Model:** U-Net with a pre-trained ResNet50 encoder via `segmentation-models-pytorch`.
*   **Preprocessing:** Green channel extraction combined with **CLAHE** (Contrast Limited Adaptive Histogram Equalization) to enhance vessel visibility.
*   **Augmentation:** Robust, on-the-fly data augmentation using the `albumentations` library to improve model generalization.
*   **Loss Function:** A hybrid of **Dice Loss** and **Binary Cross-Entropy (BCE)** to handle class imbalance and optimize segmentation overlap.
*   **Evaluation:** Performance is measured with standard metrics: Dice Score (F1), IoU (Jaccard), Accuracy, Precision, and Recall.

## Drive Link
All project components, including the dataset, source code, and pre-trained model, are available at the following Google Drive link:

[Drive link to Code, Dataset and Model](https://drive.google.com/drive/folders/1A2c0WoA6eDdrMJh0BqzXuFKALkEnRFLE?usp=sharing)

## Workflow

The entire process is contained within the main Python script and follows these steps:

1.  **Load & Preprocess Data:** Images and masks are loaded, preprocessed with CLAHE, and augmented.
2.  **Train the Model:** The U-Net is trained on the training set, with performance monitored on a validation set after each epoch.
3.  **Checkpointing:** The model with the best validation Dice score is automatically saved.
4.  **Evaluate on Test Set:** The best model is loaded and run on the unseen test data to calculate final performance metrics.
5.  **Visualize Results:** The script outputs a visual comparison of the model's predictions against the ground truth masks.