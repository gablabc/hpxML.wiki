Here is a description of the class that applies machine learning to predict chunk size.

The fields of the class are the following:

Field | Type | Description
------------ | ------------- | -------------
Number_of_features| int | Number  of features collected during data generation
Number_of_classes | int |Number of chunk size candidates
weightsm | MatrixXf | matrix of weigths in the model
gradient | MatrixXf | gradient calculated by gradient descent


These are the public functions of the class

fit(MatrixXf X,MatrixXf Y,MatrixXf execution_times,float eta,float threshold,float time_threshold,int Max_ite,bool print)