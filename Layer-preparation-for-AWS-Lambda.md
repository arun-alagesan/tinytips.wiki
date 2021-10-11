How to bundle the dependencies of python packages to AWS Lambda

Challenge : The pyodbc package has dependencies of unix odbc, MS SQL odbc drivers to be available for the AWS Lambda to work in the cloud.

There is no out of box support for the AWS Lambda to run the python code with pyodbc in the clould

Solution is to bundle the unix odbc, MSSQL and pyodbc as layer to the AWS Lambda to reduce the foot print of the actual code.
