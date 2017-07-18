Usage of pyclustering core 'CCORE library' ('ccore.so' for linux and 'ccore.dll' for windows) is set for each instance of algorithm or oscillatory network separately.

**There is no way to switch on 'CCORE' globally**, because some pyclustering objects do not have CCORE implementation.

There are several examples that demonstrate how to use the core of the library:
```python
# DBSCAN uses CCORE: the last parameter.
dbscan_instance = dbscan(sample, 0.5, 3, True);
dbscan_instance.process();
```