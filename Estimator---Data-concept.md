Types of data input
-------------------
* Streamed
* Random access

Types of estimators
-------------------
* Single dataset in memory; one-shot estimation: ```estimate(X)```
* Large dataset that needs to be fed in batches: ```add_data(X, **params)```, conclude by executing the estimation.
* Multi-pass Estimation: data needs to be fed multiple times to complete Estimation (e.g. two-pass covariance estimation: i) compute mean, ii) compute covariance from mean-free data)
* Estimator is updated many times with different data sets (e.g. mini-batch k-means, stochastic approximation)

Estimator logic
---------------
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

