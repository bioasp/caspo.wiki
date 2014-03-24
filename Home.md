Here you will find all the required information to install and use **caspo**. If you find any issue, please report it [here](https://github.com/bioasp/caspo/issues).

## Pre-requisites
Basically, you need to have a Python (2.7.x) environment working with or able to build, NumPy. Below, we provide instructions for most popular platforms. Also, you may want to try some of the [Scientific Python distributions](http://www.scipy.org/install.html#scientific-python-distributions), which provide _out-of-the-box_ Python environments for scientific computing. In that case, some of the steps below may be omitted depending on the platform and what distribution have you installed.

### Cross-platform using [conda](http://conda.pydata.org/)
Install conda using the corresponding [installer](http://conda.pydata.org/miniconda.html#miniconda), then run
```
$ conda create -n caspo-env numpy pip
$ source activate caspo-env
```
and go to [Install](#install). For more details on conda, we refer to their documentation.

### Windows
* [Python](https://www.python.org/download/releases/2.7.6)
* [numpy](http://www.numpy.org/): using the corresponding [pre-built installer](http://www.scipy.org/install.html#individual-binary-and-source-packages)

You may want to add `C:\Python27` and `C:\Python27\Scripts` to the system PATH.

### Ubuntu
Due to version conflicts (on the python package zope.interface), it is mandatory to use a [virtual environment](http://www.virtualenv.org/) in Ubuntu.
```
$ apt-get install python-dev python-pip python-virtualenv
$ virtualenv caspo-env
```
Next, you need to make sure of using always `python` or `pip` located in `/path-to/caspo-env/bin/`

### Fedora
```
$ yum install python-devel
```

### Mac OSX
* [Xcode](https://developer.apple.com/xcode/)
* Command Line Tools
```
$ xcode-select --install
```
If you are not using any of the Scientific Python distributions, you may want to try [ScipySuperpack](http://fonnesbeck.github.io/ScipySuperpack/)

## Install
To install **caspo** you should use [pip](http://pip.readthedocs.org/). If you are using Fedora you can use `yum install python-pip`. If you are using Ubuntu you must use `pip` within the created virtual environment. If you have installed some Scientific Python distribution, you should check whether `pip` is provided or how it should be installed. If none of the previous applies and you don't have it yet, download the script [get-pip.py](https://raw.github.com/pypa/pip/master/contrib/get-pip.py)
```
$ python get-pip.py
```

If you have installed a version of **caspo** previous to series 2, we strongly recommend you to uninstall it first. You may do this by running:
```
$ pip uninstall caspo
```
Next, you can install **caspo** by running:
```
$ pip install caspo
```
The following dependencies will be automatically downloaded and installed accordingly:
* [numpy](http://www.numpy.org/)
* [networkx](http://networkx.github.io/)
* [pyparsing](http://pyparsing.wikispaces.com/)
* [pydot](https://code.google.com/p/pydot/)
* [zope.component](https://pypi.python.org/pypi/zope.component/4.2.1)
* [zope.interface](https://pypi.python.org/pypi/zope.interface/4.1.1)
* [pyzcasp](https://pypi.python.org/pypi/pyzcasp)

## Usage
Once **caspo** is installed, you will have the `caspo` command-line tool on your system PATH:
```
$ caspo --help
usage: caspo [-h] [--quiet] [--out O] [--version]
             {control,visualize,design,learn,test,analyze} ...

Reasoning on the response of logical signaling networks with Answer Set Programming

optional arguments:
  -h, --help            show this help message and exit
  --quiet               do not print anything to standard output
  --out O               output directory path (Default to './out')
  --version             show program's version number and exit

caspo subcommands:
  for specific help on each subcommand use: caspo {cmd} --help

  {control,visualize,design,learn,test,analyze}
```
The _runtime_ requirements depends on which subcommands you are interested on. Nevertheless, the recommended setup to cover all available subcommands would be to install:

* [clingo >= 4.3.0 (with Lua)](https://sourceforge.net/projects/potassco/files/clingo/)
* [gringo >= 4.3.0](https://sourceforge.net/projects/potassco/files/gringo/)
* [clasp >= 3.0.2](https://sourceforge.net/projects/potassco/files/clasp/)

Note that depending on your system, pre-compiled binaries might be available in the links above.

By default **caspo** subcommands will look for either _clingo_, _gringo_ or _clasp_ in the system PATH, hence before running **caspo** you should check for the following:
```
$ clingo --version
clingo version 4.3.0
Address model: 64-bit

libgringo version 4.3.0
Configuration: with Python 2.7.5, with Lua 5.2.3
Copyright (C) Roland Kaminski
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
Gringo is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

libclasp version 3.0.1
Configuration: WITH_THREADS=1 (Intel TBB version 4.0)
Copyright (C) Benjamin Kaufmann
License GPLv2+: GNU GPL version 2 or later <http://gnu.org/licenses/gpl.html>
clasp is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
```
Alternatively, if _clingo_ is not available in the system PATH you need to use the corresponding subcommand with `--clingo PATH-TO-CLINGO-BIN` (analogously with `--gringo` and `--clasp`). Run `caspo {cmd} --help` or follow the links below for more details on the arguments for each subcommand.

In order to test that **caspo** is fully functional, you can run the special subcommand `test` using different test cases:
```
$ caspo test --help
usage: caspo test [-h] [--clingo C] [--gringo G] [--clasp C]
                  [--testcase {Toy,LiverToy,LiverDREAM,ExtLiver}]

optional arguments:
  -h, --help            show this help message and exit
  --clingo C            clingo solver binary (Default to 'clingo')
  --gringo G            gringo grounder binary (Default to 'gringo')
  --clasp C             clasp solver binary (Default to 'clasp')
  --testcase {Toy,LiverToy,LiverDREAM,ExtLiver} testcase name
```
If no test case is provided the _Toy_ test case is used:
```
$ caspo test
Testing caspo subcommands using test case Toy.

Copying files for running tests:
	Prior knowledge network: pkn.sif
	Phospho-proteomics dataset: dataset.csv
	Intervention scenarios: scenarios.csv

$ caspo --out out learn out/pkn.sif out/dataset.csv 10 --fit 0.1 --size 5

Wrote out/networks.csv

$ caspo --out out control out/networks.csv out/scenarios.csv

Wrote out/strategies.csv

$ caspo --out out analyze --networks out/networks.csv --midas out/dataset.csv 10 --strategies out/strategies.csv

Wrote out/networks-stats.csv
Wrote out/networks-mse-len.csv

Searching input-output behaviors... 3 behaviors have been found over 5 logical networks.

Wrote out/behaviors.csv
Wrote out/behaviors-mse-len.csv
Wrote out/variances.csv
Wrote out/core.csv
Wrote out/strategies-stats.csv
Wrote out/summary.txt

caspo analytics summary
=======================
Total Boolean logic networks: 5
Total I/O Boolean logic behaviors: 3
Weighted MSE: 0.1100
Core predictions: 87.50%
Total intervention strategies: 3

$ caspo --out out design out/behaviors.csv out/dataset.csv

Wrote out/opt-design.csv

$ caspo --out out visualize --pkn out/pkn.sif --networks out/networks.csv --midas out/dataset.csv --strategies out/strategies.csv --union

Wrote out/pkn.dot
Wrote out/network-1.dot to out/network-5.dot
Wrote out/networks-union.dot
Wrote out/strategies.dot
```
Once the test has finished, you will find all the resulting files in the output directory.

For either `caspo learn` or `caspo analyze` you only need to install:

* [clingo >= 4.3.0](https://sourceforge.net/projects/potassco/files/clingo/)

If you are planning to run `caspo design`, then you need to make sure that `clingo` is installed with support for `Lua` scripting language.

* [Lua](http://www.lua.org/)

You can make sure of this by looking for:
```
libgringo version 4.3.0
Configuration: with Python 2.7.5, with Lua 5.2.3
```
on the result from `clingo --version`.

In order to run `caspo control`, you need to install:

* [gringo >= 4.3.0](https://sourceforge.net/projects/potassco/files/gringo/)
* [clasp >= 3.0.2](https://sourceforge.net/projects/potassco/files/clasp/)

### More details about caspo subcommands
* [learn](caspo-learn)
* [analyze](caspo-analyze)
* [design](caspo-design)
* [control](caspo-control)
* [visualize](caspo-visualize)