<div align="center">

# ✍️ Handwritten Digit Classifier

### A linear SVM that reads 8×8 handwritten digits, with a Streamlit demo

![Python](https://img.shields.io/badge/Python-2464A4?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-AC592E?style=for-the-badge)](LICENSE)

</div>

---

## ✨ Highlights

| | |
|---|---|
| 🎯 **97.5% test accuracy** | On 360 held-out images the model never trained on |
| 🖼️ **1,797 digit images** | scikit-learn Digits dataset, each image 8×8 pixels |
| 🧠 **Simple, honest model** | StandardScaler + linear SVM (C = 1.0) in one Pipeline |
| 🖥️ **Interactive demo** | Pick a held-out image in Streamlit and see the prediction vs the true label |

## How it works

1. `training.py` loads the Digits dataset and keeps a stratified 20%
   (360 images) aside for testing, with `random_state=42`.
2. A Pipeline scales the 64 pixel values and trains a linear SVM on the
   remaining 1,437 images.
3. The fitted Pipeline is saved to `digit_pipeline.joblib`, reloaded, and
   checked to reproduce the same predictions.
4. `app.py` recreates the same held-out split, shows one image at a time,
   and predicts its digit on request.

## 🚀 Run locally

```bash
pip install -r requirements.txt
python training.py
python -m streamlit run app.py
```

> Teaching demo using held-out Digits images. Predictions can be wrong, and
> the model only knows this dataset's 8×8 digit style.


---

## 📜 License

This project is released under the **[MIT License](LICENSE)**.

You are welcome to use, copy, modify and share this project — **but credit is
required**: the copyright notice **"Copyright (c) 2026 Abdul Rafay Awan"** and
the license notice must be included in all copies or substantial portions of
the software. Please also link back to this repository when you build on it.
