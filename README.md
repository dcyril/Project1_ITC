Prerequisites: Make sure you have Python installed with the following libraries:
numpy,pandas,scikit-learn,matplotlib,seaborn


Cirrhosis Patient Outcome Prediction
This project uses a rule-based system to classify patient data from the "Cirrhosis.csv" dataset and then builds a neural network from scratch to predict these classifications. 
The goal is to determine a patient's insurance category ("Normal" or "Premium") based on key medical indicators.

1) Dataset Information
The dataset used is Cirrhosis.csv, which contains clinical data from a study on cirrhosis of the liver.

3) Methodology
The project follows these steps:
  2.1) Data Loading and Exploration:
  2.2) The dataset is loaded using Pandas.
  2.3) Initial exploration includes checking data types and identifying missing values

3)Feature Engineering:

3.1) The Age feature, originally in days, is converted to years (age_years).

  A target variable, target, is created to classify patients for insurance purposes. 
  A patient is assigned to the "Premium" category (1) if they meet two or more of the following conditions, otherwise, they are "Normal" (0):

  Codition Selected or considered for Target Variable
    Stage > 3
    Serum Bilirubin (Bilirubin) is greater than 3 mg/dl.
    Albumin is less than 3.0 gm/dl.
    Edema is present despite diuretic therapy (Edema code 1.0).

4 Histologic stage of disease (Stage) is 3 or greater.



5) Data Preprocessing:

    A subset of features is selected for modeling: age_years, bilirubin, albumin, stage, and edema.
    
    These features are normalized using Z-score standardization.
    
    The data is split into training (60%), validation (20%), and testing (20%) sets.

Model Development:

  A simple neural network with 2 hidden hidden layer is built from scratch using NumPy.

Architecture:

  Input Layer: 5 neurons (for the 5 selected features)
  
  Hidden Layer: 6 neurons with a ReLU activation function.

  Output Layer: 2 neurons (for 'Normal' and 'Premium' classes) with a Softmax activation function.

The model uses forward and backward propagation to learn weights and biases.

Results
The model was trained for 1500 epochs with a learning rate of 0.11. 

