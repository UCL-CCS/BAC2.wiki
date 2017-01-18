# BAC 2.0 High Level Design

![BAC2.0 Architecture](https://github.com/UCL-CCS/BAC2/blob/master/docs/figures/BAC2-most-general-2.png)

BAC 2.0 is a ground up rewrite of the BAC tool intended to unify and simplify the maintenance and use of the tool, and provide a platform on which new functionality can built. 

Key points: 
* Developed in Python
* [[Python API|APISpec]] encapsulates core functionality
* [[Python API|APISpec]] code wrap around other libraries and services, e.g. Radical CyberTools
* Command line user interface wraps around API
* Commands take the form `bac build [options]`