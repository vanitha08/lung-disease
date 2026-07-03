# ConvNeXt Lung Disease Notebook

This repository contains the notebook `ConvNeXt_Lung (1).ipynb`, which implements a lung disease classification workflow using TensorFlow/Keras and a ConvNeXt-based architecture.

## Contents
- `ConvNeXt_Lung (1).ipynb`: Jupyter notebook for data loading, preprocessing, model building, training, evaluation, and Grad-CAM explainability.

## Notebook Overview
1. Mount Google Drive and extract the dataset in Colab.
2. Explore dataset classes and sample images.
3. Preprocess images using resizing, normalization, and data augmentation.
4. Define a ConvNeXt-style model with a custom coordinate attention block.
5. Build training and validation pipelines using `tf.data`.
6. Train the model with checkpointing and fine-tuning.
7. Evaluate performance with classification reports, confusion matrix, accuracy/loss curves, and ROC/precision-recall plots.
8. Generate Grad-CAM visualizations for explainability.

## Dataset Assumptions
- The notebook uses the `COVID-19_Radiography_Dataset` folder structure.
- Each class should contain an `images` subfolder and a corresponding `masks` subfolder for masked preprocessing.
- Example dataset path: `/content/drive/MyDrive/covid/COVID-19_Radiography_Dataset`

## Notes
- The notebook is configured for Google Colab and uses `drive.mount` to access files from Google Drive.
- Adjust paths and batch sizes as needed for your local or cloud environment.

## How to Use
1. Open `ConvNeXt_Lung (1).ipynb` in Jupyter or Colab.
2. Update the dataset path if necessary.
3. Run cells sequentially to prepare data, build the model, train, and evaluate.
4. Save or export results after training.

## Requirements
- Python 3.x
- TensorFlow
- Keras
- OpenCV
- matplotlib
- seaborn
- scikit-learn
- pandas
- numpy
- PIL

## License
This notebook is intended for educational and research use.
