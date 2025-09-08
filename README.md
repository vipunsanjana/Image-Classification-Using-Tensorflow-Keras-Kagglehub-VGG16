

# 🐱🐶 Cat vs Dog Classifier with TensorFlow & Keras

This project demonstrates the use of a **pretrained VGG16 model** for **image classification** on a **cats and dogs dataset**. The implementation includes **dataset downloading, model training, evaluation, saving/loading the model, and prediction on new images** – all in Python.

---

## 📌 Features

* Download and preprocess the **Cats and Dogs dataset** using `kagglehub`
* Build a **VGG16-based classifier** with TensorFlow/Keras
* Train and evaluate the model with **categorical crossentropy loss**
* Use **Adam optimizer** for training
* Save and reload the trained model (`model_vgg16.h5`)
* Visualize training history (loss & accuracy curves)
* Predict new images (cat or dog)

---

## 📂 Project Structure

```

Image-Classification-Using-Tensorflow-Keras-Kagglehub-VGG16/
│── data/                                     # Script to train the model
│── image_classification_using_tensorflow.ipynb        # Script to predict new images
│── requirements.txt        # Dependencies
│── README.md               # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/Image-Classification-Using-Tensorflow-Keras-Kagglehub-VGG16.git
cd Image-Classification-Using-Tensorflow-Keras-Kagglehub-VGG16

# Install dependencies (Python 3.8+ recommended)
pip install -r requirements.txt
```

---

## 🚀 Usage

1. **Download the dataset**:

```python
import kagglehub
path = kagglehub.dataset_download("tongpython/cat-and-dog")
```

2. **Visualize training history**:

* Loss curve: `LossVal_loss.png`
* Accuracy curve: `AccVal_acc.png`

---

## 📊 Example Output

```
Total training images: 8000
Total testing images: 2000
Epoch 1/10
 - loss: 0.6921 - accuracy: 0.5123 - val_loss: 0.6822 - val_accuracy: 0.5600
...
Prediction for Dog.jpg: Dog
```

---

## 🛠️ Tech Stack

* Python 3.8+
* TensorFlow & Keras
* matplotlib, numpy, PIL

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | AI & ML | Fullstack DevOps*

---
