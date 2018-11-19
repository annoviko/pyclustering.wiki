There are steps that defines process to upload release to PyPi.
1. Clone release branch from pyclustering repository, for example:
```bash
$ mkdir pyclustering-release
$ cd pyclustering-release
$ git clone https://github.com/annoviko/pyclustering.git . -b <version>.rel
```
2. Download release pyclustering's binaries from cloud using secure token.
3. Prepare a package for distribution:
```bash
$ python3 setup.py sdist
```
4. Upload the package to test PyPi repository using proper credentials:
```bash
$ twine upload dist/* -r testpypi
```
5. Install the package from test PyPi and run unit and integration tests:
```bash
$ pip3 install --index-url https://test.pypi.org/simple/ pyclustering
$ cd <path_to_package>
$ python3 pyclustering/tests/tests_runner.py
```
6. Open page where uploaded pyclustering's package is presented and check correctness of the page.
7. Release can be uploaded to PyPi inly in case of successful testing:
```bash
$ twine upload dist/* -r pypi
```