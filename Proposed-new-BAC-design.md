# System Preparation

## Drug Builder

*  Including hybrid topologies (TIES)

## Model completion [New]

*  Model missing loops
*  Apply biological unit (BIOMT)
*  Create from new PDB format XML/mmCIF
*  Parameterize or replace non standard residues

# BAC Builder / System Builder

* Apply user specified mutations to proteins
    *  Insertions and deletions [New] ?
    *  Specify by target sequence (or relative to reference)
* Select residue protonation states [Partially New]
* Protonation state of drug ?
* Incorporate disulphides
* Ions
    * Load parameters if necessary
    * Option to build binding site using explicit bonds?
* Solvate
    * Counter ions
    * Select pH [New] ?
    * Select geometry [New] ?
* Prepare topology
    *  AMBER
    *  CHARMM
    *  GROMOS
    *  OPLS
    *  Joint/multiple topologies for TI
* Complex, receptor, drug simulations (2/3 trajectory ESMACS)
* Create runscripts
    *  NAMD
    *  OpenMM
    *  CHARMM
    *  AMBER
    *  GROMACS

## Drug docking [New] ?

# Job Execution/ management

* Run jobs on chosen target
* Return data from remote site
* Database of submitted jobs
* Record run metadata (target system etc)
* Scan logs for further metadata (e.g. NAMD version)

# BAC Analyse

* MMPBSA
* Normal mode
* TI [New]
* Structural analyses [New]
    * User specified scripts?
    * Standard analses
* Automated equilibration analysis [example code](https://github.com/choderalab/automatic-equilibration-detection) [New]

# Software to checkout

* OpenMM/Omnia [http://www.omnia.md/]
* FESetup [https://ccpforge.cse.rl.ac.uk/gf/project/ccpbiosim/]
* Sasmol [https://github.com/madscatt/sasmol] / SASSIE [http://www.smallangles.net/sassie/trac]
* PyRosetta [http://www.pyrosetta.org/]
* MMTSB [https://mmtsb.org/]
* HTMD [https://www.htmd.org/]
* AutoDock VINA [http://vina.scripps.edu/]
* ExTASY [http://www.extasy-project.org/] & [https://radical-cybertools.github.io/ensemble-md/index.html]
* RDKit [http://www.rdkit.org/]
* kekule.js [http://partridgejiang.github.io/Kekule.js/]
