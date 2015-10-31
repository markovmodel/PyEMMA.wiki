Types of data readers
---------------------
We can consider different types of Readers for mass data:

1. *Streamed*: Data are read fully from beginning to end. 
2. *Ordered access*: Data are read from beginning to end, but with a list which trajectories / frames should be read. This list is ordered, in order to avoid unnecessary seeking operations and multiple open/close operations on the same file.
3. *Random access*: Trajectories and frames can be provided in random order.

Currently we have implemented 1. and all algorithms (TICA etc) operate on streamed data. This is inconvenient with algorithms that require many passes through the data (k-means), and with algorithms that only work with a fraction of the data at a time (mini-batch k-means). We currently have only workarounds for these cases: 2. can be emulated by generating an ordered list and skipping/streaming through files in order to collect only the requested coordinates into memory. 3. can only be realized if we can fit the data in memory (as done in k-means).
In order to implement 2. and 3. efficiently we need file types / storage strategies that support some sort of indexing. For example, xtc files are especially bad for random access, but we could create an index when opening the file first and then saving an index file for future access.

Types of estimators
-------------------
Correspondingly, we have different times of estimators, in terms of how they need their data:
* Single dataset in memory; one-shot estimation: ```estimate(X)```
* Large dataset that needs to be fed in batches: ```add_data(X, **params)```, conclude by executing the estimation.
* Multi-pass Estimation: data needs to be fed multiple times to complete Estimation (e.g. two-pass covariance estimation: i) compute mean, ii) compute covariance from mean-free data)
* Estimator is updated many times with different data sets (e.g. mini-batch k-means, stochastic approximation)

Ideally, we would have a match between Reader and Estimator.

Push versus pull
----------------
**1) Push data into estimators** When streaming data, we can push the data into the estimator. In this case the streamed reader has reference to the data and to the attached estimators. 
*Advantages:*
* We can attach multiple estimators and feed every chunk of data read to all of them. 
* This way, estimators that can run in parallel (e.g. computation of a mean and the sparse features in a PCA/TICA estimation) can be fed.
*Problems:*
* Data exchange needs to be triggered by the streamed reader. The streamed reader needs to *ask* the Estimators if they are finished, or if they need e.g. more passes.
* This approach only works for streaming, but not with random / ordered access.

```
Dependencies:                              Data flow:
Data <--- Streamer ---> Estimator 1        Data ---> Streamer ---> Estimator 1
               |                                         |
               +------> Estimator 2                      +------> Estimator 2
```

**2) Estimator pulls the data**

TICA two-pass algorithm

```python
def myfunc(X):
    """ lala
    """
    return X
```


```
Data ---> mean     ---> +--------+
  |                     |        |
  +-----> sparsify ---> | Covars | ---> Eigenvalue solver ---> Transformer
  |                     |        |
  +-------------------> +--------+
```

