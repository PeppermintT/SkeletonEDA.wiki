### What is a confusion matrix?
A confusion matrix is a table layout that allows the performance of a classifier to be visualised. Such a matrix can be applied to a binary classifier (two classes) or a classifier with any number of classes for which the true values are known. A confusion matrix is not used when numeric values are being predicted (eg regression model).

Within a confusion matrix we find the following:
* True Positives (TPs): the number of positive instances that the classifier correctly identified as positive.
* True Negatives (TNs): the number of negative instances that the classifier correctly identified as negative.
* False Positives (FPs): the number of instances the classifier identified as positive but are actually negative.
* False Negatives (FNs): the number of instances the classifier identified as negative but are actually positive.

What is a good classifier?
Ideally a classifier has a large TP and TN and small numbers for FP and FN.

### Example of a binary classifier

I am starting with an example set out by DataSchool and I will try and build on this so I grasp the principles with more complex classifiers. I find that it is a leap from saying "the principles apply to a classifier where classes > 2" to actually understanding that. [Specifically I am going to work out what this means for a larger classifier.]

[Example ](https://www.dataschool.io/simple-guide-to-confusion-matrix-terminology/):![](https://www.dataschool.io/simple-guide-to-confusion-matrix-terminology/)

We have n= 165 patients. They have either tested positive for something or not. 
We can see that:
*50 were predicted to not have the illness and actually don't. TN
*100 were predicted to have the illness and actually do. TP
*10 were predicted to have the illness and don't. We falsely predicted the positive class. FP (Also known as Type 1 Error)
*5 were predicted to not have the illness and actually do. We falsely predicted the negative class. FN ( Also known as Type 2 Error)

The next step is to work model evaluation metrics. These metrics will help us choose between models:

* True Positive Rate/ Recall (ML Lingo)/ Sensitivity (Sciency Lingo) : Those who actually have the illness are predicted to have it. TP/actual yes = (100/105 = 0.95)
* True Negative Rate (Specificity may be the more common term) : It's actually no and it's predicted no. TN/actual no (50/60 = 0.83)
* False Positive Rate: When it is actually no, how often does it predict yes. FP/actual no (10/60 = 0.17)

There are a few other important concepts & terms:
* Accuracy : how often is the classifier correct. ((TN + TP)/ n). (50 + 100)/ 165 = 0.91)
* Misclassification or Error Rate: how often is it wrong. This is 1- Accuracy or (FP + FN)/n). 15/165 = 0.09
* Precision - when it predicts yes (or in this case illness) how often is it correct. TP/ predicted yes (100/110 = 0.91)
* Prevelance - how often does yes (in this case illness) occur in the sample. Actual yes/total (105/165 = 0.64)

### Model outputs
Software output won't have labels like in the blog. Basically we need to check documentation for layout of confusion matrix.
Scikit learn layout is actual on the left, predicted on the top. This is the layout the blog post uses. (Task - S - find the docs and read them).



### What about when there are more than two classes?
If you have more than two classes it is confusing to use these terms (TP, TN, FP, FN). 
So some metrics are adapted for multi class models.

Accuracy and misclassification (error) rates extend naturally to multi-class models.
Accuracy is computed by adding numbers across the diagonal and dividing by the total number of predictions.

### Where next
 - re-listen to the youtube (link in inbox) video on 3 classes. (19 mins onwards)
-Look at J model output and think how it applies
- find the sci kit learn documentation that tells me how a confusion matrix is laid out for sci kit learn.

### Sources
Big Science and Big Data Analytics, EMC Education Services, page 224-225
https://www.dataschool.io/simple-guide-to-confusion-matrix-terminology/
