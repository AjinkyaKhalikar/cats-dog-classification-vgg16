# 🐱 Cats vs Dogs Classification using VGG16 (Transfer Learning)

## 📌 Project Timeline
- Developed: July 2024  
- Type: Computer Vision  
- Approach: Transfer Learning (VGG16 pretrained on ImageNet)

---

## 📖 Overview
This project builds upon a basic CNN approach by leveraging **transfer learning** using the VGG16 architecture.

Instead of training a model from scratch, pretrained convolutional layers from VGG16 were used as a feature extractor, allowing the model to achieve better performance on a relatively small dataset.

---

## 🚀 Motivation
After observing overfitting and limited performance in a custom CNN model, this project explores how pretrained deep learning models can improve generalization and convergence speed.

---

## ⚙️ Data Preprocessing & Augmentation
Data preprocessing was performed using `ImageDataGenerator`:

- `rescale = 1./255` → Normalize pixel values  
- `target_size = (150, 150)` → Match input size requirements  
- `batch_size = 20`  
- `class_mode = 'binary'`  

Augmentation techniques were applied to improve generalization.

<img width="790" height="893" alt="image" src="https://github.com/user-attachments/assets/ba415879-d9f6-48cf-be4a-5d755fa0829f" />


---

## 🧠 Model Architecture

### 🔹 Base Model: VGG16
- Pretrained on **ImageNet**
- Convolutional base used as a **fixed feature extractor**
- Top layers removed (`include_top=False`)

---

### 🔹 Custom Classification Head
- Flatten layer  
- Fully connected (Dense) layers  
- Final sigmoid layer for binary classification

<img width="863" height="550" alt="image" src="https://github.com/user-attachments/assets/d78145ee-98d8-403e-a4dc-21b6d102e543" />

---

### 🔹 Training Strategy
- Frozen convolutional layers (no retraining)  
- Only top layers trained  
- Reduced training time and improved efficiency  

---

## 📊 Results
- Faster convergence compared to custom CNN  
- Improved validation performance(96% validation accuracy)  
- Better generalization on unseen data

  <img width="671" height="434" alt="image" src="https://github.com/user-attachments/assets/ef5e5750-502a-4455-9920-7f1a1c9c4932" />


> Achieved higher accuracy than baseline CNN model(Shows 90% accuracy on new data which is significantly higher than custom CNN which had 75%)

---

## 📈 Key Insights
- Transfer learning significantly improves performance on small datasets  
- Pretrained features capture rich visual representations  
- Reduced risk of overfitting compared to training from scratch  

---

## 📚 What I Learned
- Practical implementation of transfer learning  
- Difference between **feature extraction** and **fine-tuning**  
- Efficient training using pretrained networks  
- Comparing deep learning approaches  

---

## ⚠️ Limitations
- Only feature extraction used (no fine-tuning)  
- Performance depends on pretrained features  
- Limited experimentation with hyperparameters  

---

## 🔁 Future Work
- Fine-tune deeper layers of VGG16  
- Experiment with ResNet / EfficientNet  
- Perform hyperparameter optimization
  
---

## 🔄 Related Project
👉 CNN from Scratch Version: [https://github.com/AjinkyaKhalikar/cats-dog-classification-cnn.git]

---

## 🛠️ Tech Stack
- Python  
- TensorFlow / Keras  
- VGG16 (ImageNet pretrained)  
- NumPy  
- Matplotlib  
