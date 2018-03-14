# Artus

## Artus configuration

* ### Wrapper configuration

	[$CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2Analysis.cfg](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/data/ArtusWrapperConfigs/Run2Analysis.cfg)

* ### JSON files
	[HiggsAnalysis/KITHiggsToTauTau/data/ArtusConfigs/Run2Analysis](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/data/ArtusConfigs/Run2Analysis)

## Samples and filelists

### 2015

* #### Data and backgrounds
	[HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15.txt](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15.txt)

* #### Higgs signal
	[HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15_HToTauTauM120-130.txt](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15_HToTauTauM120-130.txt)

* #### Complete (data, background, signal)
	[HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15_plusHToTauTauM120-130.txt](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15_plusHToTauTauM120-130.txt)

### 2016

TODO

## Execute the complete analysis

* ### NAF
	```
	HiggsToTauTauAnalysis.py -b naf \
	@$CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2Analysis.cfg \
	-i $CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15_plusHToTauTauM120-130.txt
	```

* ### RWTH
	```
	HiggsToTauTauAnalysis.py -b rwthtier2 @$CMSSW_BASE/src/Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg  \
	@$CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2Analysis.cfg \
	-i $CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_collection_SM_Run2Analysis_Fall15_plusHToTauTauM120-130.txt
	```

## Statistical Analysis

- https://github.com/cms-analysis/CombineHarvester/blob/SM2016-dev/HTTSM2016/Protocol_SM_Htt_2016.md

## Miscellaneous

- Sources for JEC uncertainties: https://twiki.cern.ch/twiki/bin/viewauth/CMS/JECUncertaintySources 
     -- With Hypernews correspondence: https://hypernews.cern.ch/HyperNews/CMS/get/higgstautau/1057/1/1.html
