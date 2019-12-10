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

**Input PDB:** This list box defines which structure will be used as
input in parKVFinder execution. The list is generated using molecular
objects loaded in the PyMOL viewer.

**Refresh List:** Refreshes the Input PDB list box of objects loaded in
PyMOL viewer.

**Upload PDB:** Loads a PDB file into PyMOL viewer and automatically
refreshes the Input PDB list box.

**Output Base Name:** This entry field defines the prefix of the output
files (cavities PDB file, results file, parameters file and output
directory name).

**Probe In:** A smaller probe that rolls around the target protein.
Usually set to a water molecule (1.4 Å).

**Probe Out:** A larger probe that rolls around the target protein,
which depending on the characteristics of the target structure, user may
adjust probe size.

**Volume Cutoff:** Defines a filter to exclude cavities with smaller
volumes than this limit. Useful to exclude uninteresting cavities from
results.

**Removal Distance:** Defines a distance to be removed from the cavity
ceiling. This length is converted to grid units by dividing it by grid
spacing.

**Step Size:** Directly defines the grid spacing used in parKVFinder
execution, which defines the number of voxels in the grid. Users can
define only one grid spacing method (Step size or Resolution).

**Resolution:** Indirectly defines the grid spacing used in parKVFinder
execution, which defines the number of voxels in the grid. There are
three possible resolutions: Low (0.6 Å), Medium (0.50 Å) and High (0.25
Å). Users can define only one grid spacing method (Step size or
Resolution).

**Surface Representation:** Selects surface type to be considered,
Solvent Accessible Surface (SAS) or Molecular Surface (VdW). 

**Cavity Representation:** Selects how parKVFinder exports its cavities
PDB file. The Filled option exports all cavity points, and the Filtered
option filters out some internal points before exporting cavities. This
parameter affects the cavities visualization and memory requirement in
PyMOL.

#### File Locations

**parKVFinder:** Defines the path to the parKVFinder executable.

**Dictionary:** Defines the path to the parKVFinder van der Waals
dictionary, which can be customized. The dictionary file contains the
Van der Waals radii for atoms of the recognized residues. This file has
a mandatory format: 

```
---------------------------------------------------------------------
# This is a comment line

#>RES (residue name in 3 letter code)
#Atom_name\t\tAtom_radius

>ALA
N       1.8240
H       0.6000
HB1     1.4870

>ARG
CB      1.9080
HB2     1.4870
2HB     1.4870

>GEN
AC      2.00
AG      1.72
AL      2.00
---------------------------------------------------------------------
```

**Output Directory:** Path to a specific output directory where all
files created by parKVFinder will be saved.

### Search Space tab

This tab features options for customizing parKVFinder's search space.

**Search Procedure:**

#### Box Adjustment

**Draw Box:** Creates a box around a user selection - (sele) object.
When the box object is drawn, Draw Box button is disabled.

**Delete Box:** Deletes the box object from PyMOL viewer and enable Draw
Box button.

**Redraw Box:** Redraw box based on a user selection - (sele) object -
and other box parameters (padding, minimum X, maximum X, minimum Y,
maximum Y, minimum Z, maximum Z, angle 1 and angle 2).

**Padding:**

**Minimum X:**

**Maximum X:**

**Minimum Y:**

**Maximum Y:**

**Minimum Z:**

**Maximum Z:**

**Angle 1:**

**Angle 2:**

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
