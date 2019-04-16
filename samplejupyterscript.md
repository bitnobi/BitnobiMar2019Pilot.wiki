Here is a sample Jupyter Notebooks script for processing some uploaded .csv data and then pushing to Bitnobi.
The corresponding sample .csv files can be found here: [[test3.csv]]

```
import csv
from Bitnobi import Api

import csv
from Bitnobi import Api

file = open('bitnobi/test3.csv','r')

# creating new bitnobi api object
bitnobiApi = Api('http://localhost:8000/api')

csvfile = csv.reader(file, delimiter=',')

# initialize bitnobi credentials, replace it with your bitnobi account
credential =  {
            'username' : 'admin',
            'password' : 'test1234',
            'name' : 'test3',
            'description' : 'test description'
        }

# given female | what are the sum, total, average id numbers
# creating data package
data = {
    'sum-female-id' : [0,2],
    'total-female-id' : [0,3],
    'average-female-id' : [0,4]
}

for row in csvfile:
#     print(row[0])
    if row[3] == 'Female' and row[0] != 'id':
        data['total-female-id'][0] += 1
        data['sum-female-id'][0] += int(row[0])

# print(data)
data['average-female-id'][0] = data['sum-female-id'][0] / data['total-female-id'][0]
print(data)



# upload data to bitnobi workflow canvas
bitnobiApi.upload(credential,data)

```