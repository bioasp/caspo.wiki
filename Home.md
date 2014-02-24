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

Note that you may need either administrator access or a [virtual environment](http://www.virtualenv.org/).

Alternatively, you can download the sources of **caspo** and run:

```
$ python setup.py install
```

## Usage
The _runtime_ requirements depends on which subcommands are you interested on. For either `caspo learn` or `caspo analyze` you only need to install:

* [clingo >= 4.3.0](https://sourceforge.net/projects/potassco/files/clingo/)

If you are planning to run `caspo design`, then you need to make sure that `clingo` is installed with support for `Lua` scripting language.

* [Lua](http://www.lua.org/)

In order to run `caspo control`, you need to install:

* [gringo >= 4.3.0](https://sourceforge.net/projects/potassco/files/gringo/)
* [hclasp](https://sourceforge.net/projects/potassco/files/hclasp/)

Note that both, `gringo` and `clingo` are available in [Debian](http://www.debian.org), [Ubuntu](http://www.ubuntu.com), [Arch Linux (AUR)](https://aur.archlinux.org/) and [Mac OS X (homebrew)](http://brew.sh/).
