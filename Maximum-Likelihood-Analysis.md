multi.rb is the command used to perform a binned maximum likelihood analysis

## Prepare the source list

Create the file *.multi (e.g.listSources.multi)
Modify listSources.multi file adding the source that you are looking for

Example:
2.0e-07 351.2 40.138743 2.1 3 2 PKS1510-089

Flux (in ph. cm-2 s-1 sr-1)
l (Galactic coordinates)
b (Galactic coordinates)
Photon index
Fixflag = 0: everything is fixed. This is for known sources which must be included in order to search for other nearby sources.
2 (fixed)
Source name


## Evaluation of parameters of the model (MLE, Maximum Likelihood Estimator)


[agileobs@agileobs ~]$ multi.rb
Usage: multi.rb FM3.119_ASDCe_I0025 OP06800.maplist4 listSources.multi OP06800.res galcoeff=0.7


OP06800.maplist4 = .maplist4 from the map creation
listSources.multi = .multi file with all the sources to be analyzed
OP06800.res = name of the output of the analysis
galcoeff=0.7 = fixing the galactic diffuse emission to 0.7

