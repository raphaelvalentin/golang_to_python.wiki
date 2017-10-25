Welcome to the golang_to_python wiki!

golang_to_python shows a simple example how to create a python module that includes a golang code with its wrap interfaces in order to be imported into python just by using a cython script.
We can note that using this strategy, it allows to simplify the wrapping interface between golang and python by:

1. removing `cgo preamble code` such as shown in [https://blog.filippo.io/building-python-modules-with-go-1-5/](https://blog.filippo.io/building-python-modules-with-go-1-5/),
2. improving the wrapping interface compatibility with different version of Python (e.g. no more #include of the Python.h headers in the golang code).
3. possibly, interfacing third party libraries such numpy into the cython script than into the python script ([https://github.com/ryanbressler/numpy2go/blob/master/numpy2go.py](https://github.com/ryanbressler/numpy2go/blob/master/numpy2go.py)).


It requires 
* golang >= 1.9 (not tested for previous version, but get issues with golang 1.6)
* python
* cython





