**Nike vs Adidas Image Classification**

A Deep Learning-based Image Classification project that identifies whether a shoe brand image belongs to Nike or Adidas using a Convolutional Neural Network (CNN).
The model is built using TensorFlow/Keras and trained on grayscale image data.

**Project Overview** 
This project uses a CNN model to classify shoe brand images into two categories:

Nike
Adidas

The images are preprocessed, resized, converted to grayscale, and fed into a deep learning model for training and prediction.

**Technologies Used**
Python
TensorFlow / Keras
NumPy
Matplotlib
PIL (Python Imaging Library)
Google Colab


**Image Preprocessing** 
The following preprocessing steps are applied:

Convert images to grayscale
Resize images to 120 x 120
Convert images into NumPy arrays
Shuffle training data
CNN Architecture

**The model contains:**

Multiple Conv2D layers
ReLU activation
MaxPooling2D
Flatten layer
Fully connected Dense layers
Output layer with softmax activation

**Loss Function:**

categorical_crossentropy

**Optimizer:**

Adam

**Metric:**

Accuracy
Model Training
model.fit(x, y, epochs=10)

The model is trained for 10 epochs on the prepared image dataset.

Prediction

The trained model can predict whether a new image belongs to Nike or Adidas.

Example:

model.predict(prediction)

**Features**

Binary Image Classification
CNN-based Deep Learning Model
Automatic Label Extraction
Image Visualization using Matplotlib
Real-time Image Prediction

**Sample Workflow**
Load dataset
Preprocess images
Build CNN model
Train the model
Predict new images
**Future Improvements**
Add more branded shoe categories
Improve dataset size for higher accuracy
Apply image normalization and augmentation
Deploy using Flask or Streamlit
Convert into a real-time web application
**Conclusion**

This project demonstrates how Convolutional Neural Networks can be used for image classification tasks in deep learning. It provides hands-on experience with image preprocessing, CNN architecture design, model training, and prediction.

**Author**
Mulavagila Hemasri
