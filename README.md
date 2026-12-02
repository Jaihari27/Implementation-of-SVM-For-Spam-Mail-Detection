# Implementation-of-SVM-For-Spam-Mail-Detection

## AIM:
To write a program to implement the SVM For Spam Mail Detection.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Detect File Encoding: Use chardet to determine the dataset's encoding.

2.Load Data: Read the dataset with pandas.read_csv using the detected encoding.

3.Inspect Data: Check dataset structure with .info() and missing values with .isnull().sum().

4.Split Data: Extract text (x) and labels (y) and split into training and test sets using train_test_split.

5.Convert Text to Numerical Data: Use CountVectorizer to transform text into a sparse matrix.

6.Train SVM Model: Fit an SVC model on the training data.

7.Predict Labels: Predict test labels using the trained SVM model.

8.Evaluate Model: Calculate and display accuracy with metrics.accuracy_score.


## Program:
```
/*
Program to implement the SVM For Spam Mail Detection..
Developed by: Jaihari S
RegisterNumber: 21222523109
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report


data = pd.read_csv("spam.csv",encoding='Windows-1252')
print(data.head())
print("Shape:", data.shape)


x = data['v2'].values  
y = data['v1'].values   

print("x shape:", x.shape)
print("y shape:", y.shape)


x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=0)

print("x_train shape:", x_train.shape)


cv = CountVectorizer()
x_train = cv.fit_transform(x_train)   
x_test  = cv.transform(x_test)        


svc = SVC(kernel='linear', random_state=42)
svc.fit(x_train, y_train)


y_pred = svc.predict(x_test)
print("\nPredicted Labels:\n", y_pred)


acc = accuracy_score(y_test, y_pred)
print("\nAccuracy Score:", acc)

con = confusion_matrix(y_test, y_pred)
print("\nConfusion Matrix:\n", con)

cl = classification_report(y_test, y_pred)
print("\nClassification Report:\n", cl)
*/
```

## Output:
<img width="742" height="776" alt="image" src="https://github.com/user-attachments/assets/8068c8c8-9585-4c93-875d-dcd0c0fce032" />


## Result:
Thus the program to implement the SVM For Spam Mail Detection is written and verified using python programming.
