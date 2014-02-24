Welcome to the **caspo** wiki!

Here you will find all the required information to install and use **caspo**.

## Install
### Pre-requisites
* [Graphviz](http://www.graphviz.org/)
* For Linux users: python-dev
* For Mac OS X users: [Xcode](https://developer.apple.com/xcode/). To install or upgrade command line tool for xcode, you may want to run `xcode-select --install`

You can install **caspo** simply by running:

```
$ pip install caspo
```

If you do not have **pip** installed on your system, you only need to download [get-pip.py](https://raw.github.com/pypa/pip/master/contrib/get-pip.py). Then run the following:

```
$ python get-pip.py
```

Alternatively, you can download the sources of **caspo** and after unpacking run:

```
$ python setup.py install
```
Note that you may need either administrator access or a [virtual environment](http://www.virtualenv.org/).

## Usage
Once **caspo** is installed, you must have the `caspo` command-line tool on your system PATH:
```
$ caspo --help
usage: caspo [-h] [--quiet] [--out O] [--version]
             {control,analyze,design,visualize,learn} ...

Reasoning on the response of logical signaling networks with Answer Set Programming

optional arguments:
  -h, --help            show this help message and exit
  --quiet               do not print anything to standard output
  --out O               output directory path (Default to current directory)
  --version             show program's version number and exit

caspo subcommands:
  for specific help on each subcommand use: caspo {cmd} --help

  {control,analyze,design,visualize,learn}
```

The _runtime_ requirements depends on which subcommands are you interested on. For either `caspo learn` or `caspo analyze` you only need to install:

* [clingo >= 4.3.0](https://sourceforge.net/projects/potassco/files/clingo/)

If you are planning to run `caspo design`, then you need to make sure that `clingo` is installed with support for `Lua` scripting language.

* [Lua](http://www.lua.org/)

In order to run `caspo control`, you need to install:

* [gringo >= 4.3.0](https://sourceforge.net/projects/potassco/files/gringo/)
* [hclasp](https://sourceforge.net/projects/potassco/files/hclasp/)

Note that both, `gringo` and `clingo` are available in [Debian](http://www.debian.org), [Ubuntu](http://www.ubuntu.com), [Arch Linux (AUR)](https://aur.archlinux.org/) and [Mac OS X (homebrew)](http://brew.sh/).
