Manual
=====

This is a comprehensive list of all PyMOL parKVFinder Tools and
parKVFinder command line interface commands.

parKVFinder PyMOL Tools
-----

**Run parKVFinder:** Executes parKVFinder. First, it checks the
consistency of parKVFinder parameters. If any of these conditions fail,
an appropriate warning message will be displayed. The cavity PDB file is
loaded into the PyMOL viewer and the results information is displayed on
the Results Visualization tab.

**Show Grid:** Creates a box of the search space for a target structure
(selected on Input PDB list box). It depends on Probe Out size and
slightly on grid spacing (Step Size or Resolution options).

**Save Parameters:** Saves a parameters file (parameters.toml) to the
current output directory without running parKVFinder.

**Restore Default Values:** Restores the initial values of all
parameters at startup of PyMOL parKVFinder Tools.

**Exit:** Exits PyMOL parKVFinder Tools.

### Main tab

This tab features the main parameters and file paths for customizing
parKVFinder's detection capabilities.

#### Main Options

**Input PDB:**

**Refresh List:**

**Upload PDB:**

**Output Base Name:**

**Probe In:**

**Probe Out:**

**Volume Cutoff:**

**Removal Distance:**

**Step Size:**

**Resolution:**

**Surface Representation:**

**Cavity Representation:**

#### File Locations

**parKVFinder:**

**Dictionary:**

**Output Directory:**

### Search Space tab

This tab features options for customizing parKVFinder's search space.

**Search Procedure:**

#### Box Adjustment

**Draw Box:**

**Delete Box:**

**Redraw Box:**

**Padding:**

**Minimum X:**

**Maximum X:**

**Minimum Y:**

**Maximum Y:**

**Minimum Z:**

**Maximum Z:**

#### Ligand Adjustment

**Ligand Adjustment:**

**Ligand PDB:**

**Refresh List:**

**Upload Ligand:**

**Ligand Cutoff:**

### Results Visualization tab

This tab displays parKVFinder results. 

#### Information

**Results File:**

**Load:**

**Input File:**

**Ligand File:**

**Output File:**

**Step Size:**

#### Descriptors

**Volume:**

**Surface Area:**

**Interface Residues:**

### About tab



Command line interface
-----


---
