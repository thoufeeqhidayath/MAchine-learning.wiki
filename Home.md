### # Log loss 
is used when we have {0,1} response. This is usually because when we have {0,1} response, 
the best models give us values in terms of probabilities.
In simple words, log loss measures the UNCERTAINTY of the probabilities of your model by comparing them to the true labels.


### Logarithmic loss (related to cross-entropy)
 measures the performance of a classification model where the prediction input is a **probability value between 0 and 1**. 
The goal of our machine learning models is to minimize this value. A perfect model would have a log loss of 0.