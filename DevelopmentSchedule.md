Releases are aimed for the following deadlines

* [Alpha 1](#alpha-1) - 31st March 2017
* [Alpha 2](#alpha-2) - 15th July 2017 
* [Beta 1](#beta-1) - 31st August 2017
* [Beta 2](#beta-2) - 15th October 2017
* [Production](#production) - 31st December 2017

Developers:
* Agastya Bhati (AB)
* Fouad Husseini (FH)
* Dave Wright (DW)
* Stefan Zasada (SZ)

## Release feature sets

### Alpha 1

1. Limited version of builder with minimal error checking (DW)
2. GROMACS job template creation (FH)
3. API specification (SZ)
4. API wrapper around Radical Cybertools (SZ)
5. API wrapper around AWS submission (SZ)

Need to chose a library to allow manipulation of PDB data - we will review the approaches taken in sasmol, Omnia PDBfixer and HTMD.

For pharma applications we require ease of building as a priority
  - checks for PDB correctness
  - ensure PDB and topology files are compatible
  - must be able to run the commands on PDBs olacted anywhere

A user friendly design giving users feedback on their machine is key to showing local users the new system is better than what we have

First steps otherwise is to determine a templating format to allow the creation of NAMD and GMX input files from editable protocol specifications

Need to ensure that we design the system to separate built systems from simulation output to allow for maximum run time flexibility

We should design in the idea of unique build/simulation IDs which will allow us to track provenance and consider more flexible storage solution later down the line

### Alpha 2

### Beta 1

### Beta 2

### Production