# Developing a Neural Network Classification Model

## AIM
To develop a neural network classification model for the given dataset.

## THEORY
The Iris dataset consists of 150 samples from three species of iris flowers (Iris setosa, Iris versicolor, and Iris virginica). Each sample has four features: sepal length, sepal width, petal length, and petal width. The goal is to build a neural network model that can classify a given iris flower into one of these three species based on the provided features.

## Neural Network Model
Include the neural network model diagram.

## DESIGN STEPS
STEP 1:
Data Collection and Understanding – Load the dataset, inspect features, and identify the target variable.

STEP 2:
Data Cleaning and Encoding – Handle missing values and convert categorical data and labels into numerical form.

STEP 3:
Feature Scaling and Data Splitting – Normalize features and split data into training and testing sets.

STEP 4:
Model Architecture Design – Define the neural network layers, neurons, and activation functions.

STEP 5:
Model Training and Optimization – Train the model using a loss function and optimizer through backpropagation.

STEP 6:
Model Evaluation and Prediction – Evaluate performance using metrics and make predictions on unseen dat
## PROGRAM

### Name:HARISH.S

### Register Number:212225243001

```python
class IrisClassifier(nn.Module):
    def __init__(self, input_size):
        super(IrisClassifier, self).__init__()
        #Include your code here

    def forward(self, x):
        #Include your code here



# Initialize the Model, Loss Function, and Optimizer

def train_model(model, train_loader, criterion, optimizer, epochs):
    #Include your code here

```

### Dataset Information
<img width="988" height="482" alt="image" src="https://github.com/user-attachments/assets/3c2aec16-f26a-4aca-8bd5-5cea67fb62e3" />

### OUTPUT
<img width="646" height="571" alt="image" src="https://github.com/user-attachments/assets/c41e414c-52c5-4bbd-85dd-850236117a47" />

## Confusion Matrix
CONFUSION MATRIX
<img width="646" height="571" alt="image" src="https://github.com/user-attachments/assets/8152db4a-7b95-4124-8ab2-abda103c7e0b" />



## Classification Report
Include classification report here
<img width="667" height="315" alt="image" src="https://github.com/user-attachments/assets/e2a10267-5bf7-4aad-8852-c0aab4d7f9d0" />

### New Sample Data Prediction
<img width="632" height="75" alt="image" src="https://github.com/user-attachments/assets/acbe07c9-4a55-4e4c-824c-68d90107d6d4" />

Include your sample input and output here

## RESULT
The neural network model was trained successfully and customer segments were predicted
