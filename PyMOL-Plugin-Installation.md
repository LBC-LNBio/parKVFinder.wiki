PyMOL Plug\-in Installation Guide
=====

If you wish to use parKVFinder with a graphical user interface on [PyMOL](https://pymol.org/), you need to install _PyMOL2 parKVFinder Tools_ for PyMOL v2.x or _PyMOL parKVFinder Tools_ for PyMOL v1.8.x. If necessary, refer to this [guide](https://github.com/LBC-LNBio/parKVFinder/wiki/PyMOL-Installation) for installing PyMOL on Linux and macOS.

# PyMOL2 parKVFinder Tools (PyMOL v2.x)

_PyMOL2 parKVFinder Tools_ is available to use with PyMOL v2.x and has been been developed using Qt interface and Python3.

First, the plug\-in requires the installation of [toml](https://pypi.org/project/toml/) module and PyMOL's native Python does not have it installed. So you need to install them:

```bash
# PyMOL v2 (python 3)
$ pip3 install toml
# In an conda environment via Anaconda Cloud
$ conda install -c conda-forge toml
```

_Note:_ [pip](https://pypi.org/project/pip/) or
[Anaconda](https://www.anaconda.com/) package management system
installation is required.

Then, to install the _PyMOL2 parKVFinder Tools_ on PyMOL v2.x, download the latest `PyMOL2-parKVFinder-Tools.zip` from [here](https://github.com/LBC-LNBio/parKVFinder/releases/latest/download/PyMOL2-parKVFinder-Tools.zip) and follow these steps:

1. Open PyMOL.
2. Go to **Plugin** menu, click on **Plugin Manager**.
3. The **Plugin Manager** window will open, go to the **Install New Plugin** tab.
4. Under **Install from local file** panel, click on **Choose file...**.
5. The **Install Plugin** window will open, select the _PyMOL2-parKVFinder-Tools_.zip` that you downloaded earliar.
6. The **Select plugin directory** window will open, select
   **/home/\<user\>/.pymol/startup** and click **OK**.
7. The **Confirm** window will open, click **OK**.
8. The **Sucess** window will appear, confirming that the plug-in has
   been installed.
9. Restart PyMOL.
10. _PyMOL2 parKVFinder Tools_ is ready to use.

Or, instead of selecting `PyMOL2-parKVFinder-Tools.zip` (Step 5), you can select `__init__.py` file on `parKVFinder/tools/PyMOL2-parKVFinder-Tools` directory tree.

# PyMOL parKVFinder Tools (PyMOL v1.8.x)

_PyMOL parKVFinder Tools_ is available to use with PyMOL v1.8.x and has been been developed using tk interface and Python.

First, the plug\-in requires the installation of [toml](https://pypi.org/project/toml/) and [future](https://pypi.org/project/future/) modules and PyMOL's native Python does not have them installed. So you need to install them:

```bash
# PyMOL v1.8.x
$ pip install toml future
# In an conda environment via Anaconda Cloud
$ conda install -c conda-forge toml
```

_Note:_ [pip](https://pypi.org/project/pip/) or
[Anaconda](https://www.anaconda.com/) package management system
installation is required.

Then, to install the _PyMOL parKVFinder Tools_ on PyMOL v1.8.x, follow these
steps:

1. Open PyMOL.
2. Go to **Plugin** menu, click on **Plugin Manager**.
3. The **Plugin Manager** window will open, go to the **Install New Plugin** tab.
4. Under **Install from local file** Group, click **Choose file...** .
5. The **Install Plugin** window will open, you select `PyMOL_parKVFinder_tools.py` on `parKVFinder/tools/tk` directory tree.
6. The **Select plugin directory** window will open, select
   **/home/\<user\>/.pymol/startup** and click **OK**.
7. The **Confirm** window will open, click **OK**.
8. The **Sucess** window will appear, confirming that the plug-in has
   been installed.
9. Restart PyMOL.
10. _PyMOL parKVFinder Tools_ is ready to use.

---
