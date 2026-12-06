# CNN Model for Image Classification

## Project Overview
This project focuses on building a Convolutional Neural Network (CNN) model for image classification using deep learning techniques. The model is trained to classify images into six different categories using the Intel Image Classification dataset.

## Dataset
- **Dataset:** Intel Image Classification
- **Source:** Kaggle
- **Classes:** Buildings, Forest, Glacier, Mountain, Sea and Street.
- **Image Size:** 150 × 150 pixels

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow / Keras
- Scikit-learn
- Seaborn

## Project Workflow

### Part A: Data Understanding and Preprocessing
- Loaded the dataset from Kaggle.
- Explored the dataset structure.
- Identified the six image categories.
- Displayed sample images.
- Resized images to 150 × 150 pixels.
- Normalised image pixel values.
- Split the training data into training and validation sets.
- Applied data augmentation techniques.

### Part B: CNN Model Development
- Built a CNN model using TensorFlow and Keras.
- Implemented three convolutional layers.
- Applied Max Pooling.
- Added Flatten and Dense layers.
- Used Dropout for regularisation.
- Compiled the model using the Adam optimiser.
- Used Early Stopping and Model Checkpoint callbacks.

### Part C: Model Evaluation and Interpretation
- Evaluated model performance using test data.
- Generated image predictions.
- Calculated Precision, Recall and F1-score.
- Visualised training and validation accuracy.
- Visualised training and validation loss.
- Generated a confusion matrix.

## Model Architecture
- Convolutional Layer 1: 32 filters
- Convolutional Layer 2: 64 filters
- Convolutional Layer 3: 128 filters
- Max Pooling Layers
- Flatten Layer
- Dense Layer: 128 neurons
- Dropout: 0.5
- Output Layer: 6 classes with Softmax activation

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run the cells sequentially.
5. The dataset will be downloaded directly from Kaggle using KaggleHub.

## Project Type
Deep Learning | Image Classification | CNN

---
**Developed as part of a Deep Learning Assignment.**
