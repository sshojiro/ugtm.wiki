
## Bug due to numpy.int8

I have encountered a bug due to `numpy.int8` and m*m implementation in `ugtm`. 
I thought to save memory by using `numpy.int8` as the data type of 
parameters for e.g., k in `eGTM.__init__`, which denotes the number of grids on edge. 
However, `numpy.int8` causes an error when `numpy.int8` times `numpy.int8` is thrown.

```zsh
$ python -c 'import numpy;print(numpy.int8(11)*numpy.int8(11))'
121
$ python -c 'import numpy;print(numpy.int8(12)*numpy.int8(12))'
-c:1: RuntimeWarning: overflow encountered in byte_scalars
-112
$ python -c 'import numpy;print(numpy.int8(12)**2) ' # quite tricky 
144
```

This behavior is quite dangerous when one used `num * num` in code 
and `ugtm` is the one. 
 

```python
$ cat paramsearch.py 
if __name__ == "__main__":
    import pandas as pd 
    from pprint import pprint 
    from ugtm.ugtm_sklearn import eGTM
    from sklearn.preprocessing import StandardScaler 
    from sklearn.pipeline import make_pipeline 
    import numpy as np 
    from sklearn.model_selection import ParameterGrid
    from sklearn.datasets import load_iris
    
    X,y = load_iris(return_X_y=True)
    
    rmse = lambda x,xhat: np.sqrt(metrics.mean_squared_error(x,xhat))
    
    params = {
        'egtm__k': np.arange(10,31).astype(np.int8),# grid on one edge 
        'egtm__m': np.arange(5,11).astype(np.int8), # num of RBF center 
        'egtm__s': np.arange(0.1,1.1,0.1).astype(np.float16), # width of RBF 
        'egtm__regul': np.arange(0.1,1.1,0.1).astype(np.float16) # reguralization param
    }
    fit_results_ = []
    pg = list(ParameterGrid(params))
    pprint(pg[1198:1202])
    p = {'egtm__k': 10, 'egtm__m': 4, 'egtm__regul': 1, 'egtm__s': 1}
    for p in pg[1198:1202]:
        model = make_pipeline(StandardScaler(), eGTM(model='responsibilities'))
        model.set_params(**p)
        r = model.fit_transform(X)
        d = dict(**p)
        print(d)
```

```python 
$ python paramsearch.py 
[{'egtm__k': 11, 'egtm__m': 10, 'egtm__regul': 1.0, 'egtm__s': 0.9},
 {'egtm__k': 11, 'egtm__m': 10, 'egtm__regul': 1.0, 'egtm__s': 1.0},
 {'egtm__k': 12, 'egtm__m': 5, 'egtm__regul': 0.1, 'egtm__s': 0.1},
 {'egtm__k': 12, 'egtm__m': 5, 'egtm__regul': 0.1, 'egtm__s': 0.2}]
{'egtm__k': 11, 'egtm__m': 10, 'egtm__regul': 1.0, 'egtm__s': 0.9}
{'egtm__k': 11, 'egtm__m': 10, 'egtm__regul': 1.0, 'egtm__s': 1.0}
~/ugtm/ugtm/ugtm_gtm.py:72: RuntimeWarning: overflow encountered in byte_scalars
  n_nodes = k*k
~/ugtm/ugtm/ugtm_gtm.py:75: RuntimeWarning: overflow encountered in byte_scalars
  matX = np.transpose(np.meshgrid(x, x)).reshape(k*k, 2)
Traceback (most recent call last):
  File "~/ugtm/paramsearch.py", line 28, in <module>
    r = model.fit_transform(X)
  File "~/miniconda3/envs/datasci/lib/python3.7/site-packages/sklearn/pipeline.py", line 391, in fit_transform
    return last_step.fit_transform(Xt, y, **fit_params)
  File "~/ugtm/ugtm/ugtm_sklearn.py", line 181, in fit_transform
    self.random_state)
  File "~/ugtm/ugtm/ugtm_gtm.py", line 84, in initialize
    matX, matM, n_nodes, n_rbf_centers, rbfWidth)
  File "~/ugtm/ugtm/ugtm_core.py", line 66, in createPhiMatrix
    Result = np.zeros([numX, numM + 1])
ValueError: negative dimensions are not allowed
```