                                         Deep Learning ICP- 3

Task 1:
Sentiment Analysis for IMDB data.
Identifying errors:
The input dimensions value is 2000 i.e the size of vocabulary in data and the output dimension is 3.
We have used softmax activation function because it can also classify the multiclass classification whereas sigmoid only classifies binomial classification. Here we can also use sigmoid because there are only 2 labels (negative, unsup), but the accuracy when using softmax is drastically high.

 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task1_1.PNG)	

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task1_2.PNG)
 

Task 2: After adding the Embedding layer and decreasing the number of epochs we can see the accuracy of the model got decreased.
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task2.PNG) 

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task2_2.PNG)

Task 3: 
We have imported data from fetch_20newsgroups from sci-kit learn datasets.
With the help of embedding layer we had fit the data and visualized loss and accuracy of both train and validation sets using matplotlib.

 
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task3_1.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task3_2.PNG)


Task 4:
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task4.PNG)

Task 5: Bonus Question

To predict the data and plot accuracy and loss using the tensor board.
We have imported tensor board and plotted the scalars for the newsgroups dataset.
 

  
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task5_1.PNG)


Below is the accuracy for training and validation data.

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task5_2.PNG) 

Below is the loss for the training and validation data.
 

 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/DL_ICP3/Task5_3.PNG)
