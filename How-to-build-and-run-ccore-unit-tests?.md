Unit-tests of ccore (C++ implementation of some parts of pyclustering library) based on [google test framework](https://code.google.com/p/googletest/). The ccore project can be opened via visual studio or via eclipse.

**Manually by makefile:**

Manual variant is prefereble because it is always keeps up-to-date and provide much more actions.
Build and run unit-tests:
```
$ cd pyclustering/ccore/
$ make ut
$ make utrun
```
Build and run unit-tests under valgrind (memory-leakage checking):
```
$ cd pyclustering/ccore/
$ make valgrind
```

**Eclipse based project:**

ccore can be opened via IDE eclipse that can be imported 'File' -> 'Import' -> 'Existing Project into Workspace' -> select folder 'ccore' -> 'Finish'.

Set unit-test as an active build target: 'Click on the project' -> 'Build Configuration' -> 'Set Active' -> 'utdebug'.

Now it can be built and executed.

**Microsoft Visual Studio based project:**

Unit-test project of ccore can be opened using file 'utcore.sln'. Now it can be built and executed.