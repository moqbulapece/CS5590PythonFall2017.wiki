**Introduction: **

Logistic regression is used to find the probability of event=Success and event=Failure. In Logistic regression the dependent variable is binary (0/ 1, True/ False, Yes/ No) in nature. Logistic regression mainly used to train various image processing systems.

**Objectives:**
Logistic regression is a well-known classification algorithm with a nice probabilistic interpretation that can be used to predict discrete values.

****Approaches/Methods:****

To train image processing systems the MNIST database (Mixed National Institute of Standards and Technology database) is used. It is a database of handwritten digits. Each image is 28 x 28 pixels, flatten to be a 1-d tensor of size 784. Tensor-Flow Learn has a script that lets us load the MNIST dataset and divide it into train set, validation set, and test set.

******Workflow:******

 Step 1: Read in data
 Step 2: Define parameters for the model
 Step 3: create placeholders for features and labels
 Step 4: create weights and bias
 Step 5: predict Y from X and w, b
 Step 6: define loss function
 Step 7: define training operation

**The codes in Python:**
[codes](https://github.com/moqbulapece/CS5590PythonFall2017/blob/master/Deep_learning_lab1_assignments/logis_regression.py)

**Datasets:**

The MNIST database (Mixed National Institute of Standards and Technology database) is used here

**Parameters:**

Here learning rate is defined as 0.01, size of batch  is  127 and take  20 epochs

**Evaluation:**

Here I achieved the accuracy of 91.32% after 20 epochs

**Conclusion:**

By increasing learning rate and epochs we can increase the accuracy. 



