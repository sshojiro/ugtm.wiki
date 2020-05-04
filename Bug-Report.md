
## Bug due to numpy.int8

```python 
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