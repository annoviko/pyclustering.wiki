**ccore** as a part of **pyclustering** library is covered by unit-tests. Unit-tests of ccore (C++ implementation of some parts of pyclustering library) based on [google test framework](https://code.google.com/p/googletest/). The ccore project can be opened via visual studio.

**Manually by makefile:**

Manual variant is prefereble because it is always keeps up-to-date and provide much more actions.
Build and run unit-tests:
```
$ cd pyclustering/ccore/
$ make ut
$ make utrun
```
To check memory-leackage (by valgrind) using unit-tests:
```
$ cd pyclustering/ccore/
$ make valgrind
```

**Microsoft Visual Studio based project:**

Unit-test project of **ccore** can be opened using solution 'ccore.sln'.
```
$ ls pyclustering/ccore/ccore.sln
```

Choose 'utcore' project, built and run it (do not forget to set it as a StartUp project).