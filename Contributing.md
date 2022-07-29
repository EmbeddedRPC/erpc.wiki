# Contributing to eRPC

The eRPC project is placed on github. Contributing can be managed there via pull-request. Use the `develop` branch as the base branch for pull-requests. Before a pull-request is created, several tasks needs to be done: the code needs to be tested and properly formatted.

For easier pull request management it is recommended to select `Allow edits from maintainers` option when creating a pull request, see [this GitHub Docs page](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

eRPC is available with an unrestrictive BSD 3-clause license and this can't be changed in pull requests. Also newly added pull request files have to be licensed as BSD 3-clause license.

## How to test eRPC code

Two types of tests are used: pytest-based tests and acceptance tests.

### erpcgen pytest based tests

These tests can be found in the [erpc/erpcgen/test](https://github.com/EmbeddedRPC/erpc/tree/develop/erpcgen/test) folder. Pytest can be executed via calling the pytest command from that directory. These tests have declared test cases in `.yml` files. Each test case has defined how an IDL file looks like and what is an expected output from that IDL file. Then, pytest generates the IDL file and calls the erpcgen application using that file. The output from the erpcgen application is controlled based on what was defined. More information can be found at [pytest](http://doc.pytest.org/en/latest/example/nonpython.html). Every time when new feature is added or bug is fixed, the test which covers that situation should be added.

Running all tests example:

```bash
~/erpc/erpcgen/test$ pytest

================================================================= test session starts =================================================================
platform linux -- Python 3.11.6, pytest-7.4.0, pluggy-1.2.0
rootdir: /home/acrios_cervenka/repozitare/acrios-erpc/erpcgen/test
collected 339 items

test_builtin_types.yml ....................................                                                                                       [ 10%]
test_comments.yml ..                                                                                                                              [ 11%]
test_enum.yml .....................                                                                                                               [ 17%]
test_error_checks_c.yml ..................................................................................................                        [ 46%]

...

============================================================ 339 passed in 77.91s (0:01:17) ============================================================
```

Running one test example:

```bash
~/erpc/erpcgen/test$ pytest test_builtin_types.yml

================================================================== test session starts ==================================================================
platform linux -- Python 3.11.6, pytest-7.4.0, pluggy-1.2.0
rootdir: /home/acrios_cervenka/repozitare/acrios-erpc/erpcgen/test
collected 36 items

test_builtin_types.yml ....................................                                                                                        [100%]

================================================================== 36 passed in 10.01s ==================================================================

```

### eRPC acceptance tests

The acceptance tests are placed in the [erpc/test](https://github.com/EmbeddedRPC/erpc/tree/develop/test) folder. These tests can be executed on Linux/Mac OS-based systems. When the use of makefiles shim code for tests is generated (``make test`` or ``make all``), then tests can be executed with python script [erpc/test/run_unit_tests.py](https://github.com/EmbeddedRPC/erpc/blob/develop/test/run_unit_tests.py). These tests are testing the whole infrastructure of the eRPC application.

```bash
~/erpc$ python3 test/run_unit_tests.py

Running test_builtin unit tests with tcp transport layer.
Starting ERPC server...
Starting ERPC client...
[==========] Running 13 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 13 tests from test_builtin
[ RUN      ] test_builtin.test_int32_in_out
[       OK ] test_builtin.test_int32_in_out (6 ms)
[ RUN      ] test_builtin.test_int32_inout
[       OK ] test_builtin.test_int32_inout (0 ms)
[ RUN      ] test_builtin.test_int32_return
[       OK ] test_builtin.test_int32_return (0 ms)
[ RUN      ] test_builtin.test_int32_allDirection
[       OK ] test_builtin.test_int32_allDirection (0 ms)
[ RUN      ] test_builtin.test_float_inout
[       OK ] test_builtin.test_float_inout (0 ms)
[ RUN      ] test_builtin.test_double_inout
[       OK ] test_builtin.test_double_inout (0 ms)
[ RUN      ] test_builtin.test_string_in_out
[       OK ] test_builtin.test_string_in_out (0 ms)
[ RUN      ] test_builtin.test_string_inout
[       OK ] test_builtin.test_string_inout (0 ms)
[ RUN      ] test_builtin.test_string_return
[       OK ] test_builtin.test_string_return (0 ms)
[ RUN      ] test_builtin.test_string_allDirection
[       OK ] test_builtin.test_string_allDirection (0 ms)
[ RUN      ] test_builtin.StringParamTest1
[       OK ] test_builtin.StringParamTest1 (0 ms)
[ RUN      ] test_builtin.StringParamTest2
[       OK ] test_builtin.StringParamTest2 (0 ms)
[ RUN      ] test_builtin.StringReturnTest1
[       OK ] test_builtin.StringReturnTest1 (0 ms)
[----------] 13 tests from test_builtin (7 ms total)

[----------] Global test environment tear-down
[==========] 13 tests from 1 test case ran. (7 ms total)
[  PASSED  ] 13 tests.

Running test_const unit tests with tcp transport layer.
Starting ERPC server...
Starting ERPC client...
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from test_const
[ RUN      ] test_const.CheckConsts
[       OK ] test_const.CheckConsts (0 ms)
[----------] 1 test from test_const (5 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (5 ms total)
[  PASSED  ] 1 test.

...
```

## How to format eRPC code

To format code, use the application developed by Google, named *clang-format*. This tool is part of the [llvm](http://llvm.org/) project. Currently, the eRPC is using the clang-format version 16.0.0, available for download [here](https://releases.llvm.org/download.html).
The set of style settings used for clang-format is defined in the [.clang-format](https://github.com/EmbeddedRPC/erpc/blob/develop/.clang-format) file, placed in a root of the eRPC directory where Python script [run_clang_format.py](https://github.com/EmbeddedRPC/erpc/blob/develop/run_clang_format.py) can be executed. This script executes an application named *clang-format-16.0*. You need to have the path of this application in the OS's environment path, or you need to change the script.
