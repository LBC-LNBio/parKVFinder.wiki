PyMOL Plug\-in Installation Guide
=====

[PyMOL](https://pymol.org/) is required if you wish to use parKVFinder
with a graphical user interface (_parKVFinder PyMOL Tools_). If
necessary, refer to this
[guide](https://github.com/LBC-LNBio/parKVFinder/wiki/PyMOL-Installation)
for installing PyMOL on Linux and macOS.

_parKVFinder PyMOL Tools_ is available to use parKVFinder with PyMOL
v1.8 and v2.2 or later. 

However, plug-in requires the installation of the
[toml](https://pypi.org/project/toml/) module and native python does not
have it installed. So you need to install it:

```bash
# PyMOL v1.8 (python 2)
$ pip install toml
# PyMOL v2.2 or later (python 3)
$ pip3 install toml
# Through Anaconda Cloud
$ conda install -c conda-forge toml
```
_Note:_ [pip](https://pypi.org/project/pip/) or
[Anaconda](https://www.anaconda.com/) package management system
installation is required.

Then, to install the _parKVFinder PyMOL Tools_ on PyMOL, follow these
steps:

1. Open PyMOL.
2. Go to **Plugin** menu &rarr; **Plugin Manager**.
3. The **Plugin Manager** window will open, go to the **Install New
   Plugin** tab.
4. Under **Install from local file** Group, click **Choose file...** .
5. The **Install Plugin** window will open, go to the **tools**
   directory at **parKVFinder** directory and select
   **parKVFinder_PyMOL_tools.py**.
6. The **Select plugin directory** window will open, select
   **/home/\<user\>/.pymol/startup** and click **OK**.
7. The **Confirm** window will open, click **OK**.
8. The **Sucess** window will appear, confirming that the plug-in has
   been installed.
9. Restart PyMOL.
10. _parKVFinder PyMOL Tools_ is ready to use.
