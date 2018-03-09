### What needs to be checked?

Weights: Stitching weights, Pileup weights, generator weights

### What is included in the eventweight? Example is listed for etau final state
* Cross section
* Generator weight, set by CrossSectionWeightProducer in Artus.
* HLT Prescale weight, set by HltProducer in Artus.
* ID Iso weight (_1) for electron = 1 by default in the code
* Identification weight (_1) for electron 
* Number of generated events weight = 1/N_generated_events, set by NumberGeneratedEventsWeightProducer in Artus.
* Pileup weight, set by PUWeightProducer in Artus.
* Trigger weight (_1) for electron 

**Generator Weight**: In the normal cases the weight that needs to be applied is the weight_per_event/sum_of_weight, where sum_of_weights = N_pos - N_neg. 
The way how it is implemented in the framework is summarised as follows: 
* getGeneratorWeight.py is used to calculate an effective weight to take into account the negative and positive weights
* GeneratorWeightProducer.cc is used to to get the weight of a single event and normalise it to the effective weight
* Number of generated event weight, which is 1/Nevents, should be applied to finalise the generator weight calculation.

### Application of Scaling Factors
* Lepton ID or trigger scale factors are provided in this github page (https://github.com/CMS-HTT/LeptonEfficiencies). The explanation of how they are calculated is given in the HiggsToTauTauWorking Twiki (https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsToTauTauWorking2016#Muon_efficiencies). 
* The provided root files include the efficiencies of both MC and Data histograms separately. For artus input, you need one root file that includes the efficiency for data and one for MC. This can be done using the following script
```
convertEfficienciesToArtusRootInput.py -i <input-dir-to-LeptonEfficiency-RootFiles>
e.g. convertEfficienciesToArtusRootInput.py -i $CMSSW_BASE/src/LeptonEfficiencies/LepEffInterface/data/2017/ 
```
which is placed under script directory of the HiggsAnalysis repository.
**Note:** Under the input-dir, there should be folders for the corresponding SF with name "Electron" or "Muon", because the binning is arranged depending on the name of the directory.
* Those input files are used in TriggerWeightProducer and IdentificationWeightProducer based on DataMcScaleFactorProducers, and the weights are calculated.
* However, if you have an input for the RooWorkSpace, then you could use the RooWorkSpaceWeightProducer which also calculates the weights for identification and trigger. **Note**: This is provided by Andrew Gilbert for 2016 sample.