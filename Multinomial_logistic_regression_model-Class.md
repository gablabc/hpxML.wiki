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
X | Features of the data set
Y | target values of the data set
execution_times | execution times for all experiments. Used to compute the error
eta | learning rate, w=w-eta*gradient
threshold | threshold to stop learning
time_threshold | minimal time difference to consider a missclassification
Max_ite | maximal number of iterations in learning
print | Boolean to print the error and the weights during learning

```cpp
void predict(MatrixXf X, int* predictions)
```
This function gets the predictions on the test set X and stores them in predictions.
