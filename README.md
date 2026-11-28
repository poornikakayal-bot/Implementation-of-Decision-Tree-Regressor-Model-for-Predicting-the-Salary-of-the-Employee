# Implementation-of-Decision-Tree-Regressor-Model-for-Predicting-the-Salary-of-the-Employee

## AIM:
To write a program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Import pandas
2.Import Decision tree classifier
3.Fit the data in the model
4.Find the accuracy score

## Program:
```
Program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.
Developed by: poornika umapathy
RegisterNumber:  212225060200
```
```
import pandas as pd
data=pd.read_csv("Salary.csv")
data.head()
data.info()
data.isnull().sum()
from sklearn.preprocessing import LabelEncoder
le=LabelEncoder()
data["Position"]=le.fit_transform(data["Position"])
data.head()
x=data[["Position","Level"]]
x.head()
y=data["Salary"]
y.head()
from sklearn.model_selection import train_test_split
x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2,random_state=2)
from sklearn.tree import DecisionTreeRegressor
dt=DecisionTreeRegressor()
dt.fit(x_train,y_train)
y_pred=dt.predict(x_test)
y_pred
from sklearn.metrics import r2_score
r2=r2_score(y_test,y_pred)
R2 score:  0.48611111111111116


dt.predict([[5,6]])
```
## Output:
<img width="1287" height="391" alt="Screenshot 2026-11-28 205306" src="https://github.com/user-attachments/assets/34045d09-da7d-48ab-88d7-a9a4f725ffe3" />
<img width="1082" height="187" alt="Screenshot 2026-11-28 205330" src="https://github.com/user-attachments/assets/787b3a61-f4f9-4cc7-a295-6dcc64576a4c" />
<img width="495" height="47" alt="Screenshot 2026-11-28 205355" src="https://github.com/user-attachments/assets/a46d6037-5a63-4a3a-a593-6bc8915686a2" />



## Result:
Thus the program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee is written and verified using python programming.
