Here is a description of the class that applies machine learning to predict chunk size.

The fields of the class are the following:

Field | Type | Description
------------ | ------------- | -------------
Number_of_features| int | Number  of features collected during data generation
Number_of_classes | int |Number of chunk size candidates
weightsm | MatrixXf | matrix of weigths in the model
gradient | MatrixXf | gradient calculated by gradient descent


These are the public functions of the class
```cpp
 void fit(MatrixXf X,MatrixXf Y,MatrixXf execution_times,float eta,float threshold,float time_threshold,int Max_ite,bool print)
```
This function fit the function f:X->Y using gradient descent.

Argument | Description
------------ | -------------
X | Features of the data set. (Number_of_experiments,number_of_features)
Y | target values of the data set. (Number_of_experiments,number_of_classes)
execution_times | execution times for all experiments. (Number_of_experiments,number_of_classes)
eta | learning rate, w=w-eta*gradient
threshold | threshold to stop learning
time_threshold | minimal time difference to consider a missclassification
Max_ite | maximal number of iterations in learning
print | Boolean to print the error and the weights during learning

```cpp
void predict(MatrixXf X, int* predictions)
```
This function gets the predictions on the test set X and stores them in predictions.


Argument | Description
------------ | -------------
X | Features of the data set. (Number_of_experiments,number_of_features)
predictions | Table of all predictions (Number_of_experiments)


```cpp
float computing_new_least_squared_err_mult_class(MatrixXf execution_times, int* predictions, int* real,float time_threashold)
```

This function outputs the error between the predictions and the reality
Argument | Description
------------ | -------------
execution_times | execution times for all experiments. (Number_of_experiments,number_of_classes)
predictions | table containing all predictions (Number_of_experiments)
real | table containing all the true target values (Number-of_experiments)
time_threshold | If the time difference is bigger than this value, an error is considered


```cpp
float retrieving_weights_multi_classes_into_text_file(float* averages,float* var,std::ofstream& myFile)
```
This function prints the averages,variances and weigths into the given text file

Argument | Description
------------ | -------------
averages | Table of averages of features (Number_of_features)
var | Table of variances of features (Number_of_features)
myFile | File where you want to print out the information





