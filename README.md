# BERR 3143 Artificial Intelligence — Waste Classification (NN vs. CNN)

Group assignment comparing a Neural Network (MLP) and a Convolutional Neural Network (CNN) for **SDG 12: Responsible Consumption and Production**.

## Dataset
- **Source:** Kaggle Garbage Classification Dataset (`https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification`)
- **Size:** 2,527 images across 6 classes (`cardboard`, `glass`, `metal`, `paper`, `plastic`, `trash`)

## Experimental Setup
- **Environment:** Google Colab (T4 GPU), Python, TensorFlow/Keras, NumPy, Matplotlib, scikit-learn
- **Split & Seed:** 70/15/15 train/validation/test split, `SEED = 42`
- **Training:** Batch size `32`, `10` epochs, `Adam` optimizer (`lr = 1e-3`), `sparse_categorical_crossentropy`

## Files in This Repository
- `AIGrpAsgn.ipynb` — Main Colab notebook with outputs
- `aigrpasgn.py` — Python script export
- `training_curves.png` — Validation accuracy and loss curves
- `cm_nn (2).png` — NN (MLP) test confusion matrix
- `cm_cnn (2).png` — CNN test confusion matrix
