PyMOL Installation
=====

The installation procedures for PyMOL are different for Linux and macOS.

Linux
-----

The easiest way is to use your distribution package manager.

```bash
$ sudo apt install pymol
```
_Note_: PyMOL version varies according to your distribution version.

Or, you can install PyMOL through [Anaconda](https://www.anaconda.com/)
package management system.

### PyMOL 1.8

An open source version of PyMOL 1.8 is available from Anaconda. However,
a conda environment must have python 2 installed.

Follow these steps:

**1.** Create a new environment and activate it: 
```bash
$ conda create --name pymol1.8 python=2.7
$ conda activate pymol1.8
```

**2.** Install PyMOL 1.8 via
[Anaconda Cloud](https://anaconda.org/mw/pymol):
```bash
$ conda install -c mw pymol
```

**3.** Try PyMOL 1.8:
```bash
$ pymol
```

### PyMOL 2

A version of PyMOL 2 is available from Anaconda. However, a conda
environment must have python 3 installed.

Follow these steps:

**1.** Create a new environment and activate it: 
```bash
$ conda create --name pymol2 python=3.7
$ conda activate pymol2
```

**2.** Install PyMOL 2 via
[Anaconda Cloud](https://anaconda.org/mw/pymol):
```bash
$ conda install -c schrodinger pymol
```

**3.** Try PyMOL 2:
```bash
$ pymol
```

***

macOS
-----

In macOS, install PyMol via Homebrew or Macport 

## via [_MacPorts_](https://www.macports.org/)

```bash
$ sudo port install pymol py-pmw py-toml py-future
```

## via [_Homebrew_](https://formulae.brew.sh/cask/xquartz) 

PyMOL requires XQuartz installation.

Install Xquartz via

```bash 
$ brew cask install xquartz
```
Or, 

An XQuartz installer is provided [here](https://www.xquartz.org/).

### PyMOL 1.8

An open source version of PyMOL 1.8 is available from Anaconda. However,
a conda environment must have python 2 installed.

Follow these steps:

**1.** Create a new environment and activate it: 
```bash
$ conda create --name pymol1.8 python=2.7
$ conda activate pymol1.8
```

**2.** Install PyMOL 1.8 via
[Anaconda Cloud](https://anaconda.org/mw/pymol):
```bash
$ conda install -c mw pymol
```

**3.** Try PyMOL 1.8:
```bash
$ pymol
```

### PyMOL 2

A version of PyMOL 2 is available from Anaconda. However, a conda
environment must have python 3 installed.

Follow these steps:

**1.** Create a new environment and activate it: 
```bash
$ conda create --name pymol2 python=3.7
$ conda activate pymol2
```

**2.** Install PyMOL 2 via
[Anaconda Cloud](https://anaconda.org/mw/pymol):
```bash
$ conda install -c schrodinger pymol
```

**3.** Try PyMOL 2:
```bash
$ pymol
```

----

If the options above does not work, you can try an installation via
_Homebrew_ package manager. A brief description of how to install open
source PyMOL for macOS is provided
[here](https://pymolwiki.org/index.php/MAC_Install).

---

