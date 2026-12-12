Perceptron Classification Project
Project Description
This project implements a Perceptron machine learning algorithm using Python and NumPy to classify data into two classes.

The program trains three binary classifiers to distinguish between the following class pairs:

• Class 1 vs Class 2
• Class 2 vs Class 3
• Class 1 vs Class 3

Features
• Load training and testing datasets from files.
• Filter data based on selected class pairs.
• Train a Perceptron classifier.
• Predict class labels.
• Calculate training and testing accuracy.
• Identify the most discriminative feature.

Technologies Used
• Python
• NumPy
• Perceptron Algorithm

Requirements
Install NumPy using:

pip install numpy
Dataset Files
The project requires two dataset files:

train.data
test.data
Each line should contain numerical features separated by commas, followed by a class label.

How to Run
1. Install Python.
2. Install NumPy.
3. Place train.data and test.data in the project folder.
4. Run the Python script:
python main.py
Output
The program displays:

• Training accuracy for each classifier.
• Testing accuracy for each classifier.
• The most discriminative feature.

Algorithm
The project uses the Perceptron algorithm, which updates weights and bias when a prediction is incorrect.

Author
Machine Learning Project
