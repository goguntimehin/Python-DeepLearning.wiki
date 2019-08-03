# Ques 1
**Python program to count contents in file that is the number of lines, words and characters in a given text file**

i uploaded a sample text file. firstly, i open the file and read my file. i store my file in the variable called data. from the code, i got the number of character from the length of my data which is 9483 characters. Number of words, i use data.split() to split my words which i got  1368 words and data.split(lines) to separate my lines i got 27 lines

![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/ques1.screenshot.PNG)

# Ques 1b
 **Read in a list of words from console and print the words in tuples by grouping first and last element, second**

I used the same Sample text file which I have 1368 words in the file because I try to understand the question( Read in a list of words from  console)  but since I already  have a list of words in my file I decided to use it. I stored the file in a variable called words because I want to print the words in tuples by grouping them. From the screenshot below, I printed the words in tuples and start to group them. Tuples must have a parentheses(). You can see the parentheses() from the output of screenshot below. i used indexing for retrieving elements in the words and slicing fetches the words for grouping.

![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/Ques1b.screenshot.PNG)

# Ques 2
 **Implement pairwise scatter plot on iris data set and then implement Naive Bayes on it and show the accuracy**

I implement a pairwise scatter plot on iris data set, I downloaded Irish data set which has different species of flowers and my target is species. import pandas as pd. Pandas is a software library written for the Python programming language for data manipulation and analysis. In particular, it offers data structures and operations for manipulating numerical tables and time series. Scikit-learn provides a helpful function for partitioning data train_test_split  which splits out the data into a training set and a test set. I split data set into two and I first plot the scatter plot making x = sepal.Length and y = sepal.width. which is show in screenshot below and later plot the pair plot using seaborn. I implement Naive Bayes on it, I started by using one of the classifier in Naive Bayes called Gaussian,We built a GaussianNB classifier. The classifier is trained using training data. We use fit() method for training it , after building a classifier,our model is ready to make a prediction, we use predict()method with test data. The model’s performance is considered good based on its prediction and how it generalizes on independent test data set. When I implement Naive Bayes with Gaussian classifier, I got an accuracy of 97% which show the quality of our model is good.

![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/Ques2.screenshot.PNG)

# Ques 3
    **implement CNN on cifar10 dataset and attain a good accuracy by tuning your hyper parameters. Cal and print your loss and accuracy**
I implement CNN on cifar10 data set. I load my data which cifar10, I normalized my data from 0-255(i.e to smaller value). One hot encode output(to_categorical)  is to make an array of one-hot vector of integers into an array of one-hot vector that keras will be able to use to fit my model  I added 32 neuron, Dropout of (0.2) for it to drop. (3,3) is my filter. I used Relu as my activation function. Used Flatten() to convert 2 Dimensional function to a Single dimensional function. I attained a good accuracy by increasing the number of epochs and reduce the of numbers of layers in the model. The more I increased my epochs the better the accuracy. E.g when my epoch = 1, my accuracy = 44.97% which is poor. The learning rate and batch_size does not really the change the accuracy. Also I notice if I trained on just 10,000 image size, my accuracy was poor. E.g  setting my X_train[:10000], Y_train[:10,000] and X_test[:1000],y_test[:1000], the accuracy was 44.97%. So attaining a better accuracy I have to train all the images, increase the number of epoch and reduce the number of layers in my model to able to achieve an accuracy of 53.83% is not that good but it is better. I set the epoch =3 to get accuracy = 53.83%. I got the test-loss= 1.2900  which is show in screenshot below. I show the Tensor board and show the loss graph in Tensor board.

![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/Ques3.screenshot.PNG)
![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/tensorboard%20graph%203.PNG)






