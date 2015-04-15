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
 

Normalized row is an feature vector of a given document. That makes it possible to apply the large number of **classification** algorithms designed for traditional structured data, which comes out of the data mining and predictive analytics fields. 


The most popular algorithms to classify a text set are:
* Naive Bayes
* logistic regression classifier(or Maximum Entropy or MaxEnt for short)

To achieve a highest performance, classifiers should be *trained* in order to provide a numeric parameters(weights and thresholds) of the model. These parameters reflects the contribution of each feature to the final classification decision. 





