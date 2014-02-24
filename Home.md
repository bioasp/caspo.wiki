Welcome to the **caspo** wiki!

Here you will find all the required information to install and use **caspo**.

### Install


### Using **caspo**
The _runtime_ requirements depends on which subcommands are you interested on. For either `caspo learn` or `caspo analyze` you only need to install:

* [clingo >= 4.3.0](https://sourceforge.net/projects/potassco/files/clingo/)

If you are planning to run `caspo design`, then you need to make sure that the `Lua` scripting language is installed before installing `clingo`.

* [Lua](http://www.lua.org/)

In order to run `caspo control`, you need to install:

* [gringo >= 4.3.0](https://sourceforge.net/projects/potassco/files/gringo/)
* [hclasp](https://sourceforge.net/projects/potassco/files/hclasp/)

Note that both, `gringo` and `clingo` are available in [Debian](http://www.debian.org), [Ubuntu](http://www.ubuntu.com), [Arch Linux (AUR)](https://aur.archlinux.org/) using `apt-get`, and [Mac OS X (homebrew)](http://brew.sh/).
