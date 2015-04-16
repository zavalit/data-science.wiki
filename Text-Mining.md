The initial step by text analysis is organizing a list of documents(the corpus) in a **term-document matrix**(TDM).

| Documents/Terms | market share | resource | project schedule | aquision |
------------------|--------------|----------|------------------|----------|
Article 1         | 1            | 0        | 1                | 2        |  
Article 2         | 1            | 1        | 0                | 0        |
Article 3         | 1            | 0        | 1                | 1        |
Article 4         | 0            | 1        | 1                | 0        |

In order to have a more consistent TDM for the further analysis, these raw indices should be *normalized*.
- **Log Frequencies** *f(wf) = 1 + log(wf)*, for wf>0

- **Binary Frequencies** *f(wf) = 1*, for wf>0

- **Inverse document frequencies**

    *idf(i,j) = 0* if word frequency for a term in a given document equal 0

    *idf(i,j) = f(wf)log(N/df)* where df is a document frequency with a given term in a corpus and N is a corpus

#### Classification 

Normalized row is an feature vector of a given document. That makes it possible to apply the large number of **classification** algorithms designed for traditional structured data, which comes out of the data mining and predictive analytics fields. 


The most popular algorithms to classify a text set are:
* **Naive Bayes**
* **logistic regression classifier**(or Maximum Entropy or MaxEnt for short)

To achieve a highest performance, classifiers should be *trained* in order to provide a *numeric parameters*(weights and thresholds) of the model. These parameters reflects the contribution of each feature to the final classification decision. 

Both Naive Bayes and logistic regression classifier are supervised classifiers and require for each training set predefined and correct class labels for each document. It enables to estimate *numeric parameters* of the model.

On the way to classify our corpus, we should be aware of the very common error  of "peeking into the future" -  not separate the training and evaluation data sets. If your create your feature vectors for the whole evaluation data set and not just for training set, your resulted model will look better for the evaluation set but not in a reality.

The analyst must first split off the subset of evaluation data and then calculate for a given subset training features(frequencies, word list, principle components, etc). When during training the modelling process hits on the extremes and oddities of the evaluation data it affect the creation and selection of features.


##### Combining Evidence
One the largest challenges of text classification is to define how much weight a feature is allowed to have in order to define a final classification decision. Most of the time, text contains many semantically equal words and it is not always clear should such words count equally or additively or somehow nonlinear toward the decision.  


#### Predictive Modeling.
In most cases there are no an *a priory* hypothesis or well-defined expectation about how specific components or aspects of texts should look like in order to address a specific problem. 
There are a bunch of methods that tries to handle a large number of predictors in order to extract important predictors and relevant information, that solve specific analytical problems:
* k-nearest Neihbor and support vector machines(SVM)
* recursive partitioning decision trees
* neural networks 
* ensembels

All that methods has a feature, that an outcome(a predictor) is known ahead of time and knows as **supervised modeling algorithms**. The model that use to be build use that outcome as a pattern.


