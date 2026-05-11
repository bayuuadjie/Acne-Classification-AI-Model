# 🧴🔬 Acne Type Classification System: VGG16 vs AlexNet Comparison

## 📌 Repository Title

**Comparative Study of VGG16 and AlexNet for Acne Type Classification Using Flask Web Application**

---

## 📖 Project Description

This project presents a **comparative deep learning–based acne type classification system** that evaluates and compares the performance of two well-known Convolutional Neural Network (CNN) architectures: **VGG16** and **AlexNet**.

The main objective of this project is to analyze the effectiveness of both models in classifying **types of acne** from facial images and to compare their performance in terms of **accuracy, precision, recall, and confidence score**.

The trained models are integrated into a **Flask-based web application** that allows users to upload acne images and obtain classification results from both models. The system uses **Ngrok tunneling** to expose the Flask server and **MySQL database** running on **Google Colab**, also connected via Ngrok, enabling remote access and real-time data storage.

---

## 🧠 System Overview

* **Input**: Facial acne images (RGB)
* **Models**:

  * VGG16
  * AlexNet
* **Output**:

  * Acne type prediction
  * Confidence score for each model
* **Backend**: Flask (Python)
* **Frontend**: HTML, CSS, JavaScript
* **Database**: MySQL (running on Google Colab via Ngrok tunnel)
* **Tunneling**:

  * Flask Web App → Ngrok
  * MySQL Database → Ngrok

---

## 🗂️ Repository Structure

```
├── model/
│   ├── vgg16_model.h5
│   ├── alexnet_model.h5
│   └── training_alexnet.ipynb
│   └── training_vgg16.ipynb
├── template/
│   └── index.html
├── dataset/
│   └── (dataset link or sample images)
├── App.ipynb
├── README.md
└── .gitignore
```

---

## 🔧 Key Features

* ✅ Acne image classification using deep learning
* ✅ Performance comparison between VGG16 and AlexNet
* ✅ Confidence score visualization for each model
* ✅ Flask-based web interface
* ✅ MySQL database integration (via Colab + Ngrok)
* ✅ Remote access using Ngrok tunneling
* ✅ Web-based image upload and prediction

---

## 📊 Acne Classification Classes

*(Adjust according to dataset)*

| Class         | Description                     |
| ------------- | ------------------------------- |
| Acne Vulgaris | Common inflammatory acne        |
| Papules       | Small red acne bumps            |
| Pustules      | Acne with pus-filled lesions    |
| Nodules       | Large and painful acne          |
| Cysts         | Severe acne with deep infection |

---

## 📈 Model Comparison Objectives

The comparison focuses on:

* Classification accuracy
* Precision and recall per class
* Confidence score consistency
* Model complexity and inference time

The results are intended to highlight the strengths and limitations of **VGG16** and **AlexNet** for medical image classification tasks.

---

## 🚀 How to Run the System (Overview)

1. Run the MySQL server on Google Colab
2. Expose MySQL using Ngrok tunneling
3. Start the Flask application locally or on Colab
4. Activate Ngrok tunneling for Flask
5. Upload an acne image via the web interface
6. View classification results and confidence scores from both models
7. Prediction results are stored in the MySQL database

---

## 🧪 Technologies Used

* Python
* TensorFlow / Keras
* Flask
* MySQL
* Ngrok
* HTML, CSS, JavaScript
* Google Colab

---

## 🎯 Project Purpose

This project is developed for **academic and research purposes**, aiming to evaluate and compare CNN architectures for **acne image classification** and to demonstrate the integration of **deep learning models into a web-based system**.

---

## 📌 Notes

* Large datasets are not included directly in this repository
* Dataset access is provided via external sources
* Model training was conducted using Google Colab

---

## 👨‍💻 Author

**Bayu Adjie**
Information Technology Student
Focus: Deep Learning, Computer Vision, and Web-based AI Systems

---

## 📜 License

This project is intended for academic and research use only.
