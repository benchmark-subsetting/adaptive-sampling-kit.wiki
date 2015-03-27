Bug Reports and Contributions
=============================

Issues and Features
-------------------

To report a bug or request a new feature please use [the project issue tracker](https://github.com/benchmark-subsetting/adaptive-sampling-kit/issues).

The following steps should be used to open an issue:

1.  Subject: Choose an explicit title, summarizing the issue.

3.  Description: Add a brief abstract of the bug. Describe the exact steps that triggered the bug, and if possible attach the files needed to reproduce it.

Contributing
------------

We are articularly interested in:

-   Patches fixing bugs or adding new features

-   Documentation fixes

-   Bug reports

Pull request are welcome !

For documentation fixes and bug reports, please use the [issue tracker](https://github.com/benchmark-subsetting/adaptive-sampling-kit/issues). 

### Running the Test Suite

ASK comes with an extensive suite of tests. Before submitting a patch, please make sure that all the tests pass, with the following command:

``` {.bash}
cd tests/
nosetests -v
```

If you submit a patch, including unit tests for your code is more than welcome and will make the patch review faster.
