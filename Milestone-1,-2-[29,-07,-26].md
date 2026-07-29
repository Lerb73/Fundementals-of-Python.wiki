I have successfully achieved my first milestones related to the aforementioned charity project.

[FoodBankCharting.py](https://github.com/user-attachments/files/30522895/FoodBankCharting.py)

`#Imports
import pandas as pd

#File Path
File_Path = "/Users/logan/Desktop/Data/FoodBankStats.xlsx"

#Give File Path to Pandas
df = pd.read_excel(File_Path, '2026')
print("Variable df is", type(df))

#Check the data types of each column
#print(df.dtypes)

#Print the first 30 rows of the dataframe
#print(df.head(30))

#Mean of Total Individuals by Month
df.groupby(df.Date.dt.month)['Total Individuals'].mean()`

Included also in this code is several diagnostic checkpoints intended to ensure proper set-up during development.

This code was developed following a plethora of guides, although, all code was developed entirely by myself; simply, I used these tutorials to teach rather than to copy.


