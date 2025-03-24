# 🎭 Facial Emotion Recognition using CNN  

This project implements a **Facial Emotion Recognition** system using a **Convolutional Neural Network (CNN)** built with TensorFlow and Keras. The model classifies facial expressions into **7 different emotions** and supports **real-time detection using OpenCV**.  

---

## 📌 Features  
✅ **Real-Time Emotion Detection**  
- Uses **OpenCV** to detect faces and classify emotions live using a webcam  

✅ **Image Preprocessing & Augmentation**  
- Rescaling, rotation, shifting, shearing, zooming, and flipping  

✅ **Deep Learning Model (CNN)**  
- 3 Convolutional layers with ReLU activation  
- Batch normalization for stable training  
- Max pooling for feature extraction  
- Dropout layers for regularization  
- Fully connected layers with softmax






You said:
i want all the required libraries
ChatGPT said:
Here’s the fully updated README.md, including all required libraries:

📁 README.md
markdown
Copy
Edit
# 🎭 Facial Emotion Recognition using CNN  

This project implements a **Facial Emotion Recognition** system using a **Convolutional Neural Network (CNN)** built with TensorFlow and Keras. The model classifies facial expressions into **7 different emotions** and supports **real-time detection using OpenCV**.  

---

## 📌 Features  
✅ **Real-Time Emotion Detection**  
- Uses **OpenCV** to detect faces and classify emotions live using a webcam  

✅ **Image Preprocessing & Augmentation**  
- Rescaling, rotation, shifting, shearing, zooming, and flipping  

✅ **Deep Learning Model (CNN)**  
- 3 Convolutional layers with ReLU activation  
- Batch normalization for stable training  
- Max pooling for feature extraction  
- Dropout layers for regularization  
- Fully connected layers with softmax activation for classification  

✅ **Training & Model Saving**  
- Trained on grayscale facial images  
- Uses **Adam optimizer** and **categorical cross-entropy loss**  
- Model is saved as `facial_emotion_model.keras`  

---

## 📂 Dataset Structure  
The dataset should be organized as follows:  

dataset/ │── train/ │ ├── angry/ │ ├── happy/ │ ├── sad/ │ ├── surprised/ │ ├── neutral/ │ ├── disgusted/ │ ├── fearful/ │ │── validation/ │ ├── angry/ │ ├── happy/ │ ├── sad/ │ ├── surprised/ │ ├── neutral/ │ ├── disgusted/ │ ├── fearful/

yaml
Copy
Edit
- Each subfolder contains images corresponding to that emotion category.  

---

## 🔧 Installation  
Ensure you have Python 3.x installed, then install the required dependencies using:  

```bash
pip install -r requirements.txt
Alternatively, install them manually:

bash
Copy
Edit
pip install tensorflow numpy opencv-python matplotlib
📜 Required Libraries
The project requires the following Python libraries:

tensorflow → Deep learning framework

numpy → Handling arrays and numerical computations

opencv-python → Face detection and real-time video processing

matplotlib → Plotting graphs (optional)

