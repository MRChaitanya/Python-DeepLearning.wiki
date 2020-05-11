Python/Deep Learning_Lab2 Report 


Team Members (10)
1.	Chaitanya Mallepudi (14) – 34%
2.	Sai Rohith Guntupally (8) – 33%
3.	Madhu Varma Rudraraju (20) – 33%


Introduction

This lab focuses on Deep Learning concepts. In this, we had implemented image classification with CNN, text classification with CNN and LSTM, Logistic Regression and Linear Regression.

Objective: 

To implement below tasks:

1.	Linear Regression
2.	Logistic Regression
3.	Text Classification with CNN
4.	Text Classification with LSTM
5.	Compare 3 and 4 results
6.	Image Classification with CNN

Requirements:

1.	Google Colab
2.	Python 3.7
3.	Anaconda Interpreter
4.	Keras
5.	TensorBoard

WorkFlow:

Task 1:-
Building Sequential model using keras implement Linear Regression & plotting a Tensor-Board & plotting loss and tuning hyperparameters lets us note how accuracy and mean absolute error changes for each case.

Code & Output :--
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/1.PNG)
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/2.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/3.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/4.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/5.PNG) 
 
 
 Changing Learning rate to 0.01

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/6.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/7.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/8.PNG)
 
 

Changing activation layer softmax:
 
 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/9.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/10.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/11.PNG)

 

Changing Batch Size to 128:
 
 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/12.PNG)
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/13.PNG)
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/14.PNG)

Hence, we can clearly say that by tuning each hyper parameter the loss and error varies. So, the accuracy also varies.


Task 2:-
Implementing Logistic Regression and by tuning the hyper parameters in each case lets see how the loss and accuracy changes in each case.
Code & Output :--

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/15.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/16.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/17.PNG)

 
By Changing the Activation function to Tanh:
  
 
 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/18.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/19.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/20.PNG)



By Changing the test size to 0.25:

 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/21.PNG)
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/22.PNG)
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/23.PNG)




Changing the optimizer to SGD:
 
 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/24.PNG)
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/25.PNG)
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/26.PNG)
 


Task3:-
Implementing Image Classification with CNN Model with Monkey Variety Data set from Kaggle.
We had classified the different variety of models by building a conv_2d model.


Code & Output:-
 

 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/27.PNG)

 ![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/28.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/29.PNG)
 


Task4:--
Implementing_text_Classification_with_CNN_Model of movie review dataset.






Code & Output:-
 
![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/30.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/31.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/32.PNG)
 

 
Task5:-
Implementing text Classification with LSTM Model and performing sentimental Analysis:

Code & Output:-

 
 

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/33.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/34.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/35.PNG)
 







Task6:--
Comparing_the_results_of_CNN _ and_LSTM_Model_for_text classification.
Tune_Parameters_to_Attain_Best_Accuracy.  
From the above 2 results we can see that the accuracy for LSTM model is higher compared to CNN model. As we are dropping the features recurrently in LSTM, the accuracy is higher. LSTM is slow for which it gives different accuracies for each time the text is given as input, where it trains for each continuous text data feed. So, LSTM model is better for text classification compared to CNN.


Task 7:--
Applying_Encoding_And_Showing_Encoding_&_Decoding_on Particular_Image with mnist dataset in keras.

Code & Output :-
  


![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/36.PNG)

![](https://github.com/MRChaitanya/Python-DeepLearning/blob/master/Module2_Lab2/Lab2/37.PNG)


 
Conclusion:
We have understood and implemented the above-mentioned concepts. The loss and accuracy graphs are plotted in tensorboard. Linear Regression, Logistic Regression models are evaluated. Text Classification is implemented using CNN and LSTM models and the accuracies are compared. Image classification is implemented using CNN.






















