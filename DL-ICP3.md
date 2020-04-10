                                         Deep Learning ICP- 3

Task 1:
Sentiment Analysis for IMDB data.
Identifying errors:
The input dimensions value is 2000 i.e the size of vocabulary in data and the output dimension is 3.
We have used softmax activation function because it can also classify the multiclass classification whereas sigmoid only classifies binomial classification. Here we can also use sigmoid because there are only 2 labels (negative, unsup), but the accuracy when using softmax is drastically high.

 	
 

Task 2: After adding the Embedding layer and decreasing the number of epochs we can see the accuracy of the model got decreased.
 
 
Task 3: 
We have imported data from fetch_20newsgroups from sci-kit learn datasets.
With the help of embedding layer we had fit the data and visualized loss and accuracy of both train and validation sets using matplotlib.

 
 





Task 4:
 
