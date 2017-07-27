# The PADME-Experiment/LE_team_analysis repository

Welcome to the LE_team_analysis wiki!

This repository will allow to track the development of PADME analysis code from developers in the Lecce team. 
Eventually the code will be deployed to production PADME repositories.

## Repository content 

### *selectorforU102*
This directory contains a TSelector class based on the structure of the U102 tuples produced by the PADMEMC (master version in the PADME-Experiment/padme-fw repository - June 2017). 

The first import works with --rootVer=6.04/14 

To launch the macro in root: 
`.L UBTF_SelectorAnalysis.C++`
`x launchTselSignal5000p.C` 
or 
`x launchTsel.C`
