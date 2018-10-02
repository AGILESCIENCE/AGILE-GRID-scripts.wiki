map.rb is the tool used for cts, exp and gas map generation.
##Example

To make maps use the map.rb.

[agileobs@agileobs ~]$ map.rb
Usage: map.rb FM3.119_ASDC2_I0025 OP06800 54894.50 54921.50 351.28925 40.138743 timetype=MJD binsize=0.5 skytype=4 dq=1 mapsize=50 <additional parameters>

The mandatory parameters are:

* filter directory, use FM3.119_ASDC2_I0025 on agileobs
* output file name prefix
* time start: contact or TT or MJD or UTC (default TT, use timetype)
* time end: contact or TT or MJD or UTC (default TT, use timetype)
* l (map center)
* b (map center)

Additional parameters which have a default value are:

1. timetype=TT
1. mapsize=50
1. emin=100
1. emax=50000
1. fovradmin=0
1. fovradmax=60
1. mapsize=40
1. binsize=0.3
1. albedorad=80
1. energybin=1
1. skytype=4 (select the matrices for the diffuse emission. We must use always 4.)
1. dq=0



## Parameters

### Positional parameters:
00) filter DIR (es: FM3.119_2_I0023, FM3.119_ASDCe_I0023, FM3.119_ASDCSTDf_I0023, FM3.119_ASDCSTDk_I0023)
01) output file name prefix
02) time start: contact or TT or MJD or UTC (default TT, use timetype)
03) time end: contact or TT or MJD or UTC (default TT, use timetype)
04) l (map center)
05) b (map center)

### Optionals:

06) timetype: CONTACT, MJD, UTC, TT, default TT
07) emin: energy min in MeV, if energybin=0, default 100
08) emax: energy max in MeV, if energybin=0, default 500000
09) fovradmin: fov rad min, to be used also with fovbinnumber, default 0
10) fovradmax: fov rad max, to be used also with fovbinnumber, default 60
11) mapsize: map size (diameter of the map in degree), default 40
12) binsize: bin size, default 0.3
13) proj: projection ARC or AIT, default ARC
14) albedorad: default 80
15) (SEL) fovbinnumber: number of bins between fovradmin and fovradmax. Dim = (fovradmax-fovradmin)/fovbinnumber, default 1
16) (SEL) energybin or eb: default 0,
	=1 activate [00030-00050] [00050-00100], [00100-00400], [00400-01000], [01000-03000], [03000, 10000], [10000, 50000])
	=2 activate [00030-00050] [00050-00100], [00100-00200], [00200-00400], [00400-01000], [01000-03000], [03000, 500000])
	=3 activate [00100-00200], [00200-00400], [00400-01000], [01000-03000])
	=4 activate [00100-00200], [00200-00400], [00400-01000])
	=5 activate [00050-00100], [00100-00200], [00200-00400], [00400-01000], [01000-03000])
	=6 activate [00100-00200], [00200-00400], [00400-01000], [01000-03000], [03000, 500000])
	=7 activate [00050-00100], [00100-00200], [00200-00400], [00400-01000], [01000-03000], [03000, 500000])
	=8 activate [00050-00100], [00100-00400], [00400-01000], [01000-03000], [03000-50000])
	=9 activate [00050-00100], [00100-00400], [00400-01000], [01000-03000], [03000, 100000], [10000, 50000])
	=10 activate [00100-00400], [00400-01000], [01000-03000], [03000, 100000], [10000, 50000])
	=11 activate [00400-01000], [01000-03000], [03000, 100000], [10000, 50000])
	=12 activate [00400-01000], [01000-03000], [03000, 100000])
   =13 activate [00100-00400], [00400-01000], [01000-03000]
   =14 activate [00100-00400], [00400-01000]
   =15 activete [00030-00050], [00050-00100], [00100-50000]
   =16 activate [00050-00100], [00100-00[3|4]00], [00[3|4]00-01000], [01000-03000], [03000, 100000], [10000, 50000])
   =17 activate [00050-00100], [00100-00200], [00200-00400], [00400-01000], [01000-03000], [03000, 10000], [10000, 50000])
17) phasecode: optional, default 2. If -1 => automatic determination ==>  if (time end  > 182692800.0 (MJD 55119.5, UTC 2009-10-15T12:00:00, fine pointing) && phasecode == -1) then phasecode = 6 (SPIN) else phasecode = 18 (POIN)
18) timelist: a file with a list of tstart/stop
19) timebinsize: optional, default 999999999
20) makelc: optional, default 0
21) lpointing: optinal, default -1
22) bpointing: optional, default -1
23) maplistgen: filename of a file with  mapspec.fovradmin >> mapspec.fovradmax >> mapspec.emin >> mapspec.emax >> mapspec.index

### EXPOSURE
23) (SEL) useEDPmatrixforEXP: use the EDP matrix to generate expmap, default 0.
24) expstep: step size of exp map gen, it depends by binsize (e.g. 0.3->3, 0.25->4, 0.1->10)
25) spectralindex: spectral index of exp map, default 2.1
26) timestep: LOG file step size, default 160

### GAS MAP
27) (SEL) skytype: 0 SKY000-1 + SKY000-5, 1 gc_allsky maps + SKY000-5, 2 SKY000-5, 3 SKY001 (old galcenter, binsize 0.1, full sky), 4 SKY002 (new galcenter, binsize 0.1, full sky)
28) skymapL: sky map low resolution
29) skymapH: sky map high resolution

### Data quality

30) dq: data quality, default 0.
	dq = 1 -> albedorad=80 ,fovradmax=60
	dq = 2 -> albedorad=80 ,fovradmax=50
	dq = 3 -> albedorad=90 ,fovradmax=60
	dq = 4 -> albedorad=90 ,fovradmax=50
	dq = 5 -> albedorad=100,fovradmax=50
	dq = 6 -> albedorad=90 ,fovradmax=40
	dq = 7 -> albedorad=100 ,fovradmax=40
	dq = 8 -> albedorad=90 ,fovradmax=30
	dq = 9 -> albedorad=100 ,fovradmax=30
	dq=0 use standard albedorad and fovradmax
31) filtercode = 0 G+L+S, filtercode=5 only G

### Aperture photometry

32) execap, AP: exec aperture photometry (default 0) - 1 AP with FITS - 2 AP with telem
33) timeslot, AP: timeslot for aperture photometry
34) ranal, AP: radius of analysis to extract event, for aperture photometry
35) execap2_evtfile
36) execap2_logfile