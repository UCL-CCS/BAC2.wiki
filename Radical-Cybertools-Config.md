Notes on the configuration for Radical Cybertools

## MongoDB

CCS runs a local MongoDB instance for use by Radical Cybertools:

* Host: crick.chem.ucl.ac.uk
* Port: 27017
* Username: radical
* Password: fg!2GT3$eB

This user has admin privileges, so it able to create new databases. The configuration details can be passed to Radical via the `RADICAL_PILOT_DBURL` variable, i.e.:

    export RADICAL_PILOT_DBURL='mongodb://radical:fg!2GT3$eB@crick.chem.ucl.ac.uk:27017/dbname'

Change `dbname` to YOUR NAME to avoid data from multiple users conflicting! 

More information on configuring MongoDB with Radical Cybertools can be found [here](http://radicalpilot.readthedocs.io/en/latest/installation.html#mongodb-service). 
