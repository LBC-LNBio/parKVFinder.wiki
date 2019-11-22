Tutorial
=====

On this tutorial, we are going to demonstrate some features of the
parKVFinder, including the graphical user interface (_parKVFinder PyMOL
Tools_) and the command-line interface.

All files used on this tutorial can be found under **input** directory, 
on the **parKVFinder** directory.

parKVFinder PyMOL Tools
-----

First, load **input/1FMO.pse** into PyMOL viewer, which loads two
objects in your scene. The **1FMO** is a subunit of a protein kinase A
and the **ligs_1FMO** is an adenosine (ADN) and a peptide kinase
inhibitor (PKI).

![](img/pymol_1.png)

### Default parameters

The default parameters are designed to make a simple and fast whole
protein prospection.

On PyMOL, open **parKVFinder PyMOL Tools** under **Plugin** tab. The
objects on the scene will be listed on the **Input PDB** listbox, on the
**Main** tab. If not, press the **Refresh List**

The **Input PDB** selection sets which object will be analyzed by
parKVFinder. Select **1FMO** on the listbox.

![](img/main_tab_1.png)

To run parKVFinder with the default parameters, just click **Run
parKVFinder** button or press **Enter**.

![](img/main_tab_2.png)

After finish running, cavities PDB is loaded into PyMOL viewer as
\<Output Base Name\>.KVFinder.output object and the results file is
loaded on the **Results Visualization** tab. Also, the focus change
automatically to **Results Visualization** tab.

![](img/results_tab_1.png)

You can select cavities on the **Volume** or **Surface Area** lists to
highlight them on a new object named **cavities**, helping to identify.
Also, can select cavities on the **Interface Residues** list to
highlight the residues in contact with the cavities on a new object
named **residues**.

![](img/results_tab_2.png)

### Change cavity ceiling

### Exploring enclosed regions with box adjustment mode

### Ligand adjustment mode

Command line interface
-----

parKVFinder has a command-line interface, which can be useful for
molecular dynamics and high-throughput analysis. It also handles the
same parameters available in parKVFinder PyMOL Tools, except for box
rotations in box adjustment mode.

---
