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

I implement a pairwise scatter plot on iris data set, I downloaded Irish data set which has different species of flowers and my target is species. import pandas as pd. Pandas is a software library written for the Python programming language for data manipulation and analysis. In particular, it offers data structures and operations for manipulating numerical tables and time series. I split data set into two and I first plot the scatter plot making x = sepal.Length and y = sepal.width. which is show in screenshot below and later plot the pair plot using seaborn. I implement Naive Bayes on it, I started by using one of the classifier in Naive Bayes called Gaussian, I create the model and fit in the model. The model’s performance is considered good based on its prediction and how it generalizes on independent test data set. When I implement Naive Bayes with Gaussian classifier, I got an accuracy of 97% which show the model is good.

![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/Ques2.screenshot.PNG)

![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/Ques3.screenshot.PNG)
![](https://github.com/goguntimehin/Python-DeepLearning/blob/master/Documentation/tensorboard%20graph%203.PNG)






