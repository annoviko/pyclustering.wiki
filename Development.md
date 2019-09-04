Thank that you are interested on contribution to **pyclustering** library by development. The best way is to contribute to the project is to create fork of the repository apply your changes, make sure that all unit-tests are passed and then create pull request.

Here you will find useful pages related to development contribution:
1. [Prepare working copy of the library](https://github.com/annoviko/pyclustering/wiki/Working-Copy-Preparation);
2. [Brief intro to pyclustering source code](https://github.com/annoviko/pyclustering/wiki/Source-Code);
3. [Run unit-tests for core of the library 'ccore'](https://github.com/annoviko/pyclustering/wiki/Unit-Testing-CCORE);
4. [Run unit and integration tests for pyclustering](https://github.com/annoviko/pyclustering/wiki/Testing-PyClustering);
5. [Build core of pyclustering library](https://github.com/annoviko/pyclustering/wiki/Core-of-the-PyClustering);

Here simple rules related to development process:
1. Development is ongoing on development branch (for example, now it is 'x.x.dev'), not on 'master';
2. Commit description show be in line with document '[Commit Policy](https://github.com/annoviko/pyclustering/wiki/Commit-Policy)';
3. Changes from development branch 'x.x.dev' are merged to 'master' only when all tests are passed;
4. Each implemented feature, for example, algorithm, must have example and tests. For example, for each clustering algorithm (pyclustering/cluster) you can find examples (pyclustering/cluster/examples) and tests (pyclustering/cluster/tests);

Here simple rules related to code:
1. [Snake case](https://en.wikipedia.org/wiki/Snake_case) style is used in code of **pyclustering** and **ccore**;
2. Enumerator members, const static variables are written in snake upper case, for example, ENUM_MEMBER_ONE, ENUM_MEMBER_TWO;
3. **ccore**: each class member should have prefix **m_**<name_class_member>;
4. **ccore**: each function/method argument should have prefix **p_**<name_argument>;

If you have any questions related to development issues **do not hesitate** to write a message using E-Mail: pyclustering@yandex.ru.