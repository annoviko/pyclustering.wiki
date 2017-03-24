The project consists of unit-tests for pyclustering based on unittest (buildin python framework) and [unit-tests for ccore](https://github.com/annoviko/pyclustering/wiki/Unit-Testing-'ccore') (C++ implementation of pyclustering) based on google test. There is description how to execute pyclustering unit-tests.

Unit-tests for pyclustering based on unittest can run:

`python pyclustering/ut/__init__.py`

Unit-tests can be run separetly for each module, for example, execute unit-tests for pyclustering.nnet.syncpr:

`python pyclustering/pyclustering/nnet/tests/__init__.py`

Unit-test can be executed separetly for each algorithm, for example, execute unit-tests for pyclustering.cluster.dbscan:

`python pyclustering/cluster/tests/dbscan_tests.py`